# Proto

SpatialCam 의 공유 gRPC 스키마. Edge ↔ Server 통신을 정의.

## 사용

다른 저장소(Edge, Server)에서 git submodule 로 가져다 사용:

```bash
# Edge / Server 저장소에서
git submodule add git@github.com:SpatialCam/Proto.git proto
git submodule update --init --recursive
```

빌드 시 각 언어별 코드 생성 (Edge: C++, Server: Java) — 빌드 스크립트는 각 저장소 내부에서 처리.

## 관련 저장소

- [SpatialCam org page](https://github.com/SpatialCam) — 전체 시스템 개요
- [Edge](https://github.com/SpatialCam/Edge), [Server](https://github.com/SpatialCam/Server)
