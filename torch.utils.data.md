# torch.utils.data
PyTorch의 핵심 데이터 로딩 유틸리티인 `torch.utils.data.DataLoader` 클래스를 제공. iterable한 데이터셋 객체로, 다음을 지원한다.
- may-style과 iterable-style 모두 구현 가능
- 데이터를 불러오는 순서에 대한 커스터마이징 가능
- 자동 배치 분할 가능
- 싱글/멀티 프로세스 데이터 로딩 가능
- 자동 메모리 고정(pinning) 가능