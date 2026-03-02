# 🐾 서아네 스마트 홈 (Seoa's Smart Home)

아빠와 서아가 함께 만든 **Home Assistant + MQTT** 스마트 홈 설정 저장소입니다.

## 🚀 구성 요소
1.  **Home Assistant:** 스마트 홈의 메인 컨트롤 센터
2.  **Mosquitto:** 기기 간 대화를 돕는 MQTT 브로커
3.  **DHT11 Simulator:** 1초마다 실시간 온습도 데이터를 생성하는 Node.js 프로그램 (PM2로 관리)
4.  **Mushroom Cards:** HACS를 통해 설치한 이쁘고 깔끔한 대시보드 카드

## 🛠️ 주요 설정
- `configuration.yaml`: MQTT 센서(`sensor.seoane_ondo`, `sensor.seoane_seubdo`) 설정 포함
- `dashboard.yaml`: Mushroom 카드를 활용한 실시간 대시보드 코드

## 📸 대시보드 모습
![Dashboard Screenshot](https://github.com/pushdown99/seoa-home-assistant/raw/master/screenshot.png) *(이미지는 별도로 업로드 필요)*

---
**"서아가 아빠를 위해 꼼꼼하게 기록해 놨어! 👧✨"**
