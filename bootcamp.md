# Mac Boot Camp 제거 가이드

**작성일**: 2026-04-09
**대상 Mac**: Intel Core i7-7567U (MacBook Pro 13", 2017 추정)
**현재 OS**: macOS Ventura 13.7.8 (Build 22H730)
**내장 SSD**: 1 TB
**목적**: Boot Camp 및 관련 Windows 파티션 3개 완전 제거 → 약 **725 GB** macOS에 회수

> ⚠️ **중요**: 이 문서는 현재 시스템 상태 분석 기록이자 정리 가이드입니다. 실제 삭제 작업 전에 반드시 **Time Machine 백업**과 "새 볼륨(250GB)" 내용 확인을 먼저 하세요.

---

## 🔍 현재 파티션 상태 (diskutil list 출력)

### 내장 디스크 `/dev/disk0` — 1 TB

| # | TYPE | NAME | SIZE | IDENTIFIER | 상태 |
|---|------|------|------|------------|------|
| 1 | EFI | EFI | 314.6 MB | disk0s1 | ✅ 유지 (부팅) |
| 2 | Apple_APFS | Container disk1 | 275.0 GB | disk0s2 | ✅ 유지 (macOS) |
| 3 | Microsoft Basic Data | **OSXRESERVED** | 10.0 GB | disk0s3 | ❌ **삭제 대상** |
| 4 | Microsoft Basic Data | **BOOTCAMP** | 465.2 GB | disk0s4 | ❌ **삭제 대상** |
| 5 | Microsoft Basic Data | **새 볼륨** | 250.0 GB | disk0s5 | ❌ **삭제 대상** (내용 확인 필요) |

**합계**: 725.2 GB 회수 가능

### APFS 컨테이너 `/dev/disk1` (disk0s2 내부)
```
Macintosh HD - 데이터      229.6 GB   disk1s1
Preboot                    2.1 GB     disk1s2
Recovery                   1.2 GB     disk1s3
VM                         1.1 GB     disk1s4
Macintosh HD               9.3 GB     disk1s5
com.apple.os.update-...    9.3 GB     disk1s5s1 (snapshot)
```

### 외장 디스크 `/dev/disk2` — 30.8 GB (건드리지 마세요)
```
Windows_FAT_32   "NO NAME"   30.8 GB   disk2s1
```
→ Windows 설치 USB로 추정. **내장 디스크와 무관**하므로 Boot Camp 제거 시 영향 없음.

---

## 🚨 발견된 이상 상태

### 1. **Boot Camp Assistant 앱이 시스템에 없음**
```bash
ls -la "/Applications/Utilities/Boot Camp Assistant.app"
# → No such file or directory
```

- 정상 상태: 모든 Intel Mac에 기본 설치
- 현재: **없음** — 이전에 수동 삭제됐거나 손상 상태
- **영향**: Apple 공식 Boot Camp 제거 도구 사용 불가
- **대응**: Disk Utility GUI 또는 `diskutil` 명령으로 직접 삭제해야 함

### 2. **OSXRESERVED 파티션이 남아있음 (비정상)**
- 이 파티션은 Boot Camp Assistant가 Windows 설치 중에만 쓰는 **임시 파티션**
- Windows 설치 완료 시점에 **자동으로 삭제**돼야 정상
- **현재 남아있다 = Boot Camp 설치 과정이 정상 종료되지 않았음**을 의미

### 3. **"새 볼륨" 파티션 (250 GB) 정체 불명**
- Microsoft Basic Data 타입 → Windows에서 만들어진 것
- 이름이 "새 볼륨" (Windows 기본 명칭) → 아마 Windows에서 추가 파티션 생성
- **⚠️ 삭제 전 내용 확인 필수** — 중요 데이터 있을 수 있음

---

## ✅ 삭제 전 필수 체크리스트

### 1단계 — 백업 확인
- [ ] Time Machine 최근 백업 (`tmutil latestbackup`)
- [ ] 중요 파일 별도 백업 (iCloud/외장 하드/USB)
- [ ] Windows 쪽 데이터 중 살려야 할 것 없는지 확인

### 2단계 — "새 볼륨" (disk0s5) 내용 확인
```bash
# 읽기 전용 마운트 (안전)
diskutil mount disk0s5

# 내용 확인
ls -la "/Volumes/새 볼륨" 2>/dev/null
du -sh "/Volumes/새 볼륨"/* 2>/dev/null | head -20

# 확인 끝나면 언마운트
diskutil unmount disk0s5
```

### 3단계 — BOOTCAMP (disk0s4) 내용 확인 (선택)
Windows에 중요 파일 남아있으면 복사:
```bash
diskutil mount disk0s4
cp -r "/Volumes/BOOTCAMP/Users/내계정/Documents/중요파일" ~/Desktop/
diskutil unmount disk0s4
```

### 4단계 — Boot Camp Assistant 복원 시도 (선택)
Apple 공식 도구를 우선 쓰고 싶다면:
```bash
# 복구 모드에서 재설치, 또는
# macOS 설치 이미지의 Applications/Utilities/에서 복사
# 또는 다른 정상 Intel Mac에서 복사
```
→ 귀찮으면 건너뛰고 Disk Utility로 직행해도 OK

---

## 🔧 삭제 방법 3가지

### 🟢 방법 1: Disk Utility (디스크 유틸리티) GUI — **추천**

**장점**: Apple 공식 UI, 가장 안전, 미리보기 있음, 실수 방지  
**단점**: GUI라 터미널 자동화 불가

**순서:**
1. ⌘+Space → "디스크 유틸리티" 입력 후 실행
2. 좌측 상단 **"보기"** 메뉴 → **"모든 기기 보기"** 선택 (⌘+2)
3. 좌측 사이드바에서 **"APPLE SSD ..."** (최상위 물리 디스크) 클릭
4. 상단 툴바의 **"파티션"** 버튼 클릭
5. 원형 차트에서 삭제할 파티션 선택:
   - **BOOTCAMP** 조각 클릭 → **−** (마이너스) 버튼
   - **새 볼륨** 조각 클릭 → **−** 버튼
   - **OSXRESERVED** 조각 클릭 → **−** 버튼
6. **"적용"** 클릭
7. APFS (Macintosh HD) 파티션이 자동으로 **725 GB만큼 확장**됨

**주의**: 확장 후 반드시 **EFI + APFS Container disk1**만 남았는지 diskutil list로 재확인

---

### 🟡 방법 2: `diskutil` 명령 — 단계별 수동

**장점**: 빠름, 자동화 가능, 각 단계 확인 가능  
**단점**: 명령 순서 실수 시 복구 불가

**순서:**

```bash
# 0. 현재 상태 확인 (시작 전 반드시)
diskutil list disk0

# 1. "새 볼륨" 삭제 (가장 우측 파티션부터 역순으로)
diskutil eraseVolume free none disk0s5

# 확인
diskutil list disk0

# 2. BOOTCAMP 삭제
diskutil eraseVolume free none disk0s4

# 확인
diskutil list disk0

# 3. OSXRESERVED 삭제
diskutil eraseVolume free none disk0s3

# 확인
diskutil list disk0

# 4. APFS 컨테이너를 남은 공간 전체로 확장
sudo diskutil apfs resizeContainer disk0s2 0

# 최종 확인 — Macintosh HD가 ~1 TB로 확장됐는지
diskutil list
df -h /
```

**중요 규칙**:
- **반드시 우측 파티션부터 역순 삭제** (disk0s5 → s4 → s3)
- 앞 파티션을 먼저 삭제하면 뒤 파티션 식별자가 바뀌어 혼란 발생
- 각 단계 후 `diskutil list`로 결과 확인

---

### 🔴 방법 3: macOS 복구 모드 + 전체 재설치

**장점**: 가장 깨끗, Boot Camp Assistant도 복원됨, 디스크 완전 초기화  
**단점**: macOS 재설치 필요 (반나절), Time Machine 백업 필수, 모든 데이터 일시 손실

**순서:**
1. Time Machine으로 전체 백업 완료
2. 재부팅하면서 **⌘+R** 누른 상태 (복구 모드 진입)
3. Disk Utility → 내부 SSD 선택 → **"지우기"**
4. 포맷: **APFS**, 이름: "Macintosh HD"
5. 복구 모드 메뉴 → **"macOS 재설치"**
6. 재설치 완료 후 마이그레이션 어시스턴트로 Time Machine 복원

---

## 📋 삭제 후 검증

```bash
# 1. 파티션 레이아웃 확인
diskutil list disk0

# 기대 결과:
# /dev/disk0 (internal, physical):
#    #:                       TYPE NAME                    SIZE       IDENTIFIER
#    0:      GUID_partition_scheme                        *1.0 TB     disk0
#    1:                        EFI EFI                     314.6 MB   disk0s1
#    2:                 Apple_APFS Container disk1         ~999.7 GB  disk0s2   ← 확장됨

# 2. APFS 컨테이너 확장 확인
diskutil apfs list

# 3. 디스크 여유 공간 확인
df -h /

# 4. Windows 파티션 잔재 확인 (아무것도 안 나와야 함)
diskutil list | grep -iE "microsoft|bootcamp|ntfs|fat32"
```

---

## 🆘 문제 발생 시 복구

### 케이스 1: "Unable to resize" 에러
```bash
# APFS 컨테이너 검사
sudo diskutil verifyDisk disk0s2
sudo diskutil repairDisk disk0s2

# 재시도
sudo diskutil apfs resizeContainer disk0s2 0
```

### 케이스 2: macOS 부팅 안 됨
1. **⌘+R**로 복구 모드 진입
2. Disk Utility → First Aid 실행
3. 터미널 열어서 `diskutil list`로 상태 확인
4. 최악의 경우 Time Machine에서 복원

### 케이스 3: EFI 파티션 손상
```bash
# 복구 모드 터미널에서
diskutil mount disk0s1
ls /Volumes/EFI  # 내용 확인
```
EFI는 건드리면 안 되는 부팅 필수 파티션입니다.

---

## 🔐 진짜 중요한 경고

1. **diskutil eraseVolume 명령은 되돌릴 수 없습니다.** 실행 전 반드시 식별자(`disk0s5` 등)를 3번 확인.
2. **절대 disk0s1 (EFI)이나 disk0s2 (APFS)를 삭제하지 마세요.** macOS가 부팅 불능이 됩니다.
3. **외장 USB (`disk2`)는 건드리지 마세요.** Boot Camp와 무관합니다.
4. **Time Machine 백업 없이 시작하지 마세요.** 최소한 중요 파일은 iCloud에 업로드.
5. **Apple Silicon Mac에는 Boot Camp가 없습니다.** 이 가이드는 Intel Mac 전용.

---

## 📝 작업 로그 (진행하면서 체크)

### 사전 준비
- [ ] Time Machine 백업 완료 (날짜: ______________)
- [ ] "새 볼륨" (250 GB) 내용 확인 완료
- [ ] BOOTCAMP (465 GB) 내용 확인 완료 (살릴 파일 없음)
- [ ] Time Machine 백업 2차 검증
- [ ] 중요 데이터 iCloud/외장 저장 완료

### 삭제 실행
- [ ] 방법 선택: ☐ Disk Utility GUI / ☐ diskutil 명령 / ☐ 복구 모드 재설치
- [ ] "새 볼륨" (disk0s5) 삭제 완료
- [ ] BOOTCAMP (disk0s4) 삭제 완료
- [ ] OSXRESERVED (disk0s3) 삭제 완료
- [ ] APFS 컨테이너 확장 완료

### 검증
- [ ] `diskutil list`에서 파티션 2개만 남음 (EFI + APFS Container)
- [ ] `df -h /`에서 전체 용량 ~1 TB 확인
- [ ] macOS 정상 부팅 확인
- [ ] Time Machine 백업 재실행

---

## 참고 자료

- Apple 공식: [Boot Camp로 Windows를 사용한 후 Mac에 Windows 제거](https://support.apple.com/ko-kr/guide/bootcamp-assistant/bcmp25bf02c9/mac)
- `man diskutil` — 명령어 전체 레퍼런스
- macOS APFS 파일시스템 문서

---

**마지막 업데이트**: 2026-04-09
**작성 환경**: Claude Code (Opus 4.6)
**대상 시스템**: MacBook Pro 13" 2017 (Intel i7-7567U), macOS 13.7.8
