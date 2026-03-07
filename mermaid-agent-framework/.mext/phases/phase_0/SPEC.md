# Phase 0: Information Gathering — SPEC

> **Diagram Type:** System Architecture
> **Date:** 2026-03-07

## Mục đích hệ thống
Hệ thống **Mobile Banking** — ứng dụng ngân hàng trên di động.

## Actors chính
- **Mobile App** — ứng dụng di động (end-user)

## Thành phần vĩ mô (Macroscopic Components)

| # | Thành phần | Vai trò |
|---|-----------|---------|
| 1 | Mobile App | Frontend — ứng dụng di động |
| 2 | Reverse Proxy | Nhận request từ Mobile App, nằm ngoài OpenShift |
| 3 | OpenShift Route | Điều hướng traffic vào cluster |
| 4 | Gateway-VNInfo Pods | Gateway nhận request, phân phối đến các VNInfo services |
| 5 | VNInfo Services | Backend chính — xử lý nghiệp vụ (business logic) |
| 6 | ESB (Bank Service) | Enterprise Service Bus — kết nối với core banking services |
| 7 | Oracle Database | VNInfo Database — lưu trữ dữ liệu |
| 8 | Redis Cache | Cache phiên làm việc (session) và dữ liệu config |
| 9 | Centralized Logging | Hệ thống log tập trung |
| 10 | Grafana | Monitoring & dashboard |

## Môi trường triển khai
- **OpenShift** (container orchestration platform)

## Luồng chính
```
Mobile App → Reverse Proxy → OpenShift Route → Gateway-VNInfo Pods → VNInfo Services
VNInfo Services → ESB → Core Banking Services
VNInfo Services → Oracle Database
VNInfo Services → Redis Cache (session, config)
```

## Quyết định & Làm rõ
- Reverse Proxy nằm **ngoài** OpenShift cluster
- VNInfo là service backend **chính** xử lý nghiệp vụ
- VNInfo gọi ESB để kết nối core banking bên dưới
- Redis dùng cho VNInfo (cache session + config)
- Database là Oracle
- Có centralized logging + Grafana monitoring
