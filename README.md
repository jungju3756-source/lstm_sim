# Weather-Lab — 기상 데이터 × RP2040 × LSTM 발전량 예측

기상 데이터와 RP2040 Modbus 발전량 데이터를 MySQL에 수집하고,  
베이스라인(HistGradientBoosting) 과 LSTM 모델로 **다음 1시간 발전량(kW)** 을 예측하는 프로젝트.

---

## 전체 구조

```
Open-Meteo API (30일 기상)
        │
        ▼
  weather_hourly          ← MySQL 테이블 (시간별 기상)
        │
        ├─ INNER JOIN (hour_time 기준)
        │
  power_hourly            ← MySQL 뷰 (power_realtime 집계)
        │
        ▼
  ┌─────────────────────────────────┐
  │  8개 Feature (시간별 1행)        │
  │  temperature, humidity,          │
  │  wind_speed, solar_radiation,    │
  │  precipitation, power_kw,        │
  │  panel_temp, panel_humidity      │
  └─────────────────────────────────┘
        │                │
        ▼                ▼
  train_baseline.py   lstm_train.py
  (t → t+1 예측)     (과거 35시간 → 다음 예측)
```

---

## 실행 결과

| 모델 | MAE (kW) | RMSE (kW) | 입력 |
|------|----------|-----------|------|
| HistGradientBoosting (Baseline) | **0.1264** | 0.1893 | 현재 t의 feature 8개 |
| LSTM | 0.2330 | 0.3008 | 과거 35시간 × feature 8개 |

> 시드 데이터가 규칙적인 sin 패턴이라 단순 모델이 더 낮은 오차를 보임.  
> 실제 불규칙 발전 데이터에서는 LSTM이 역전하는 경우가 많음.

---

## 파일별 상세 설명

### `db.py` — MySQL 연결 및 저장

```python
def env(name, default=None):
    # .env 파일의 환경변수를 읽고, 없으면 RuntimeError 발생
    # 설정 누락을 조기에 감지하기 위해 None이면 즉시 에러

def get_conn():
    # pymysql로 MySQL 연결 객체 반환
    # autocommit=False → 명시적 commit() 필요 (롤백 가능)

def save_weather_hourly(rows):
    # weather_hourly 테이블에 INSERT
    # ON DUPLICATE KEY UPDATE → 같은 (obs_time, source, location_key)가
    # 이미 있으면 UPDATE, 없으면 INSERT (UPSERT)
    # 중복 실행해도 안전하게 동작
```

**MySQL 테이블 구조:**
```sql
weather_hourly
  obs_time      DATETIME   -- 관측 시각 (1시간 단위)
  source        VARCHAR    -- 'openmeteo' 또는 'public'
  location_key  VARCHAR    -- 지점 식별자 (예: 'gunsan')
  temperature   DECIMAL    -- 기온 (℃)
  humidity      DECIMAL    -- 습도 (%)
  wind_speed    DECIMAL    -- 풍속 (m/s)
  solar_radiation DECIMAL  -- 일사량 (W/m²)
  precipitation DECIMAL    -- 강수량 (mm)
  raw_json      JSON       -- API 원본 응답 보관

power_realtime
  measured_at   DATETIME   -- 측정 시각 (1초~수초 단위)
  device_id     VARCHAR    -- 'RP2040-EMU-01'
  power_kw      DECIMAL    -- 발전량 (kW)
  temperature   DECIMAL    -- 패널 온도
  humidity      DECIMAL    -- 패널 습도

power_hourly (VIEW)
  -- power_realtime을 시간 단위로 AVG 집계한 뷰
  -- DATE_FORMAT(measured_at, '%Y-%m-%d %H:00:00') 로 그룹핑
```

---

### `weather_openmeteo.py` — Open-Meteo 기상 API

```python
API_URL = "https://archive-api.open-meteo.com/v1/archive"
# 과거 재분석 데이터 (ERA5). API 키 없이 무료 사용 가능

def fetch_api_json(day):
    # 하루치 API 응답 JSON을 그대로 반환
    # 10절: JSON 구조 확인용

def fetch_hourly(start, end):
    # start ~ end 기간의 시간별 데이터를 DB 저장 형식으로 변환
    # hourly.time[i] 와 hourly.temperature_2m[i] 가 같은 인덱스 = 같은 시간
    # → obs_time, source, location_key, temperature, ... 딕셔너리 리스트 반환

def _at(values, idx):
    # 배열에서 안전하게 값을 꺼냄 (None/범위초과 처리)
```

**요청 파라미터:**
```
latitude=35.95, longitude=126.70  ← .env의 LAT, LON (군산 기본값)
start_date / end_date              ← YYYY-MM-DD
hourly=temperature_2m,relative_humidity_2m,wind_speed_10m,
       shortwave_radiation,precipitation
timezone=Asia/Seoul
```

---

### `weather_public.py` — 공공데이터 ASOS API

```python
API_URL = "http://apis.data.go.kr/1360000/AsosHourlyInfoService/getWthrDataList"
# 기상청 종관기상관측(ASOS) 시간자료
# .env의 DATA_GO_KR_SERVICE_KEY (Decoding 키) 필수

def fetch_hourly(start, end):
    # 날짜 루프로 하루씩 호출 (API가 하루 단위만 지원)
    # response.header.resultCode == "00" 이면 정상
    # item.tm  → obs_time
    # item.ta  → temperature
    # item.hm  → humidity
    # item.ws  → wind_speed
    # item.rn  → precipitation
    # solar_radiation은 공공 API 미제공 → None으로 저장
```

> 현재 `.env`에서 `WEATHER_SOURCE=openmeteo` 로 설정됨.  
> 공공 API 키가 있을 때만 `WEATHER_SOURCE=public` 으로 변경.

---

### `collect_weather.py` — 기상 API JSON 확인 (1일)

```python
def main():
    # .env의 WEATHER_SOURCE 에 따라 openmeteo 또는 public 모듈 선택
    # 어제(today - 1) 하루치 JSON을 파일로 저장
    # 출력: weather_api_openmeteo_YYYY-MM-DD.json
    # DB 저장 없음 — API 응답 구조 확인 전용
```

**실행:**
```powershell
uv run python collect_weather.py
```

---

### `collect_weather_backfill.py` — 기상 30일 일괄 수집

```python
def main():
    # 인자: 수집할 일수 (기본 30)
    # end   = 어제
    # start = end - (days - 1)
    # fetch_hourly(start, end) → DB 저장
    # 이미 있는 행은 UPSERT로 갱신 (중복 실행 안전)
```

**실행:**
```powershell
uv run python collect_weather_backfill.py 30
# weather_hourly에 약 720행 (30일 × 24시간) 저장
```

---

### `collect_rp2040_modbus.py` — RP2040 Modbus 실시간 수집

```python
def create_modbus_client():
    # .env의 MODBUS_MODE에 따라 RTU(시리얼) 또는 TCP 클라이언트 생성
    # rtu: pyserial 필요, COM4, 9600bps
    # tcp: ModbusTcpClient, 에뮬레이터 포트

def read_measurements(client, slave_id):
    # Holding Register 0번부터 3개 읽기 (FC=0x03)
    # regs[0] / 100.0 → power_kw   (RP2040에서 × 100 전송)
    # regs[1] / 10.0  → temperature (RP2040에서 × 10  전송)
    # regs[2] / 10.0  → humidity    (RP2040에서 × 10  전송)

def main():
    # 1초 간격으로 무한 루프
    # 읽은 값 → power_realtime 테이블에 UPSERT
    # Ctrl+C로 종료
```

**RP2040 레지스터 규약:**
```
주소 0: power_kw    × 100  (예: 235 → 2.35 kW)
주소 1: temperature × 10   (예: 283 → 28.3 ℃)
주소 2: humidity    × 10   (예: 650 → 65.0 %)
```

**실행:**
```powershell
uv run python collect_rp2040_modbus.py
# [INFO] Modbus RTU COM4@9600, slave_id=1
# [OK] power_realtime 2026-06-06 14:30:01 2.35kW
# Ctrl+C 로 종료
```

---

### `ml_shared.py` — ML 공통 모듈

```python
FEATURES = [
    "temperature", "humidity", "wind_speed", "solar_radiation",
    "precipitation", "power_kw", "panel_temp", "panel_humidity"
]
SEQ_LEN    = 35      # LSTM 입력 시퀀스 길이 (35시간)
TEST_RATIO = 0.2     # 테스트셋 비율 (80/20 분할)

def load_joined():
    # weather_hourly ⋈ power_hourly INNER JOIN
    # JOIN 조건: DATE_FORMAT(obs_time, '%Y-%m-%d %H:00:00') = hour_time
    # 결측 처리:
    #   solar_radiation → 0.0 (공공 API 미제공)
    #   precipitation   → 0.0
    #   나머지          → ffill → bfill → 0.0

def make_baseline_xy(df):
    # 시각 t의 8개 feature → 시각 t+1의 power_kw
    # X: data[:-1]  (0 ~ N-2행)
    # y: y[1:]      (1 ~ N-1행)
    # → 한 행씩 밀어서 "다음 시간 예측" 구조 생성

def make_sequences(df, seq_len=35):
    # LSTM용 슬라이딩 윈도우
    # MinMaxScaler로 0~1 정규화 (전체 데이터 기준)
    # X[i] = scaled[i-35 : i]  shape: (35, 8)
    # y[i] = scaled[i, power_kw_index]
    # scaler 반환 → 역변환에 사용

def inverse_power_kw(scaler, y_scaled):
    # 정규화된 예측값 → 실제 kW 단위로 역변환
    # scaler의 data_min_, data_max_ 에서 power_kw 범위만 추출
```

---

### `train_baseline.py` — 베이스라인 모델

```python
# 모델: HistGradientBoostingRegressor (sklearn)
# 입력: 시각 t의 8개 feature (power_kw 포함)
# 출력: 시각 t+1의 power_kw
#
# HistGradientBoosting을 선택한 이유:
#   - 결측값(NaN) 자동 처리
#   - 빠른 학습 속도
#   - 작은 데이터(~700행)에서 안정적인 성능
#
# 학습/평가:
#   - 시계열 순서 유지 (shuffle 없음)
#   - 앞 80% 학습, 뒤 20% 테스트
#   - MAE, RMSE, R² 출력 및 metrics_baseline.json 저장
```

**실행:**
```powershell
uv run python train_baseline.py
# [BASELINE] HistGradientBoosting - 8 features (t) -> power_kw (t+1)
#   test MAE  (kW): 0.1264
#   test RMSE (kW): 0.1893
#   test R2:        0.9873
```

---

### `lstm_train.py` — LSTM 모델

```python
# 모델: LSTM(64) → Dense(1)
# 입력: 과거 35시간 × 8 feature (MinMaxScaler 정규화)
# 출력: 다음 시각 power_kw (정규화 값 → 역변환)
#
# 구조:
#   LSTM(64, input_shape=(35, 8))
#     → 35 타임스텝의 시계열 패턴 학습
#     → 내부 hidden state 64차원
#   Dense(1)
#     → 단일 출력값 (정규화된 power_kw)
#
# 학습 설정:
#   optimizer = adam
#   loss      = mse
#   epochs    = 8
#   batch_size = 32
#
# 평가:
#   역변환 후 실제 kW 단위로 MAE, RMSE 계산
#   metrics_baseline.json 과 MAE 비교 출력
```

**실행:**
```powershell
uv run python lstm_train.py
# Epoch 1/8 ... val_loss: 0.0450
# ...
# Epoch 8/8 ... val_loss: 0.0038
# [LSTM] past 35h x 8 features -> power_kw
#   test MAE  (kW): 0.2330
#   test RMSE (kW): 0.3008
#
# [COMPARE] Baseline vs LSTM MAE (kW)
#   Baseline: 0.1264
#   LSTM:     0.2330
```

---

## 환경 설정 (`.env`)

```env
WEATHER_SOURCE=openmeteo       # openmeteo(키 없음) 또는 public(ASOS 키 필요)
LAT=35.95                      # 군산 위도
LON=126.70                     # 군산 경도
LOCATION_KEY=gunsan

DATA_GO_KR_SERVICE_KEY=        # 공공 API 키 (WEATHER_SOURCE=public 일 때만)
ASOS_STN_ID=108                # 군산 관측소 번호

MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=weather
MYSQL_PASSWORD=weatherpass
MYSQL_DATABASE=weather

MODBUS_MODE=rtu                # rtu(시리얼) 또는 tcp(에뮬레이터)
MODBUS_PORT=COM4               # RP2040 연결 포트
MODBUS_BAUD=9600
MODBUS_HOST=127.0.0.1
MODBUS_TCP_PORT=5020
MODBUS_SLAVE_ID=1
DEVICE_ID=RP2040-EMU-01
```

---

## 실행 순서

```powershell
# 1. MySQL 컨테이너 시작 (최초 1회 또는 재시작)
docker start weather-mysql

# 2. 기상 30일 수집 (weather_hourly ~720행)
uv run python collect_weather_backfill.py 30

# 3. RP2040 실시간 수집 (power_realtime — Ctrl+C로 종료)
uv run python collect_rp2040_modbus.py

# 4. 베이스라인 학습
uv run python train_baseline.py

# 5. LSTM 학습 및 비교
uv run python lstm_train.py
```

---

## 패키지 구성

```
requests        — HTTP API 호출 (Open-Meteo, 공공 API)
pymysql         — MySQL 연결
python-dotenv   — .env 파일 로드
pymodbus        — Modbus RTU/TCP 클라이언트
pyserial        — Modbus RTU 시리얼 통신 (pymodbus 의존)
pandas          — 데이터프레임, SQL 조회
scikit-learn    — MinMaxScaler, HistGradientBoosting, 평가지표
tensorflow      — Keras LSTM 모델
```

```powershell
uv add requests pymysql python-dotenv pymodbus pyserial
uv add pandas scikit-learn
uv add tensorflow
```
