# Overview
## 프로젝트 목적
* 의류 보관함의 온도를 관리하고, 저장된 의류의 종류를 파악하는 시스템
* IoT 기반으로 데이터를 저장 및 분석하며, Wi-Fi를 통해 서버와 통신
## 기본 기능
* 온도 측정 및 의류 정보 표시
* SD 카드에 온도 및 의류 정보 저장
* Wi-Fi 기반 객체 인식 (서버로 이미지 전송 후 분석 결과 수신)
* AC 릴레이를 통한 온도 조절 (히터 ON/OFF)
* 버튼을 통한 수동 조작

> 추가 전체 시스템 구조 다이어그램 작성 필요

# Hardware Setup
## 사용한 부품 및 사양
* ESP32-S3-DevKitC-1-N32R8V (ESP32-S3 보드)
* DS18B20 (온도 센서, 1-Wire 통신)
* SD 카드 모듈 (SPI 통신)
* OLED 디스플레이 (I2C 통신)
* 4-bit LED (SPI 통신)
* AC Relay (GPIO 핀 제어)
* Button (GPIO 핀 제어)
* ESP32-CAM

> 추가 핀 연결 방법과 전원관리(전압 변환 여부 등) 작성 필요

# Software Architecture
> 프로젝트 구조, 모듈화 설계 방법 등 작성 필요

> 각 모듈 별 역할 정리 필요

> 각 시스템 동작 흐름도 추가 필요
# Implementation Steps

# Data Storage & Communication
> 각 데이터 저장 방식 및 구조 설명 필요

> 통신 방식 설명 필요

# Testing & Debugging

> 모듈 별 테스트 결과, 통합 테슽트 결과 작성 및 오류 발생 시 대응 방안 정리

# Optimization & Future Improvements

> 성능 최적화, 추후 개선 사항 