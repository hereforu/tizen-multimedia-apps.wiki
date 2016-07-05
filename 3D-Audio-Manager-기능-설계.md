# **3D Audio Manager 기능 설계**

글쓴이: 이승빈(mercileesb@sogang.ac.kr)  
초기 요구사항 명세(Software Requirements Specification) 을 참조하였습니다.

***

## **Audio Source 선택**
| 항목 | Audio Source 선택 |
| ---- | ----|
| Pre Condition | 1. 3D Audio Manager를 실행하여 새 작업 선택 <br> 2. Source 와 Listener 위치 선택 중 추가 Source 선택 |
| Main Scenario | 1. App은 Device 내 저장되어 있는 Audio 파일이 열거된 Check Box 선택 상자를 보여준다. <br> 2. 사용자는 Check Box 선택을 통해서 복수 개의 Audio 파일을 선택할 수 있다. |
| Alternative<br>Scenario | A.2 Authoring 작업 중 진입한 경우는 기존 선택한 Audio 파일들에 Check 표시를 하여 보여준다. <br> A.3 선택 상자는 취소 버튼을 제공하여 Source 선택을 취소하고 새 작업 취소 또는 이전 상태로 돌아갈 수 있도록 한다. |
| Exception<br>Scenario | E.1 Audio 파일이 없을 경우, Audio 파일 없음 메시지를 보여주고 새 작업 취소 또는 이전 상태로 돌아간다. <br> E.2 사용자가 기존 선택한 Source 포함 5개를 초과하는 파일을 선택하려고 시도하는 경우, 5개 Source까지 지원한다는 메시지와 함께 마지막 파일 선택을 해제한다.|
| Post Condition | 새 작업이 취소되거나 복수개의 Audio 파일 선택이 완료된다. <br> Source가 생성된다. |
| Constraints | Audio Source로서 WAV 파일만 지원한다. |
| 평가 방법 | 선택한 Audio 파일만큼 source가 생성됬는지 확인한다. |


***

## ** Listner 와 Source 위치 선택 **
| 항목 | Listner 와 Source 위치 선택 |
| --- | ----------------------------|
| Pre Condition | 1. Source 선택 완료 |
| Main Scenario | 1. App 은 새롭게 선택된 Source들을 Listner를 중심으로 임의 배치해 제시한다. <br> 2. 사용자는 Drag & Drop를 통하여 Source와 Listener 위치를 자유롭게 조정한다. <br> 3. 사용자는 Play 버튼을 눌러 위치가 반영된 Sound를 재생한다. |
| Alternative<br>Scenario | A.1	이미 위치 선정된 source와 listener 정보는 last memory 되어 새작업 수행 전까지 유진된다. <br> A.3 자동 재생 Option을 두어 Drop과 동시에 Position이 반영된 Sound를 재생할 수 있도록 한다. |
| Exception<br>Scenario | E.3. 재생이 불가능한 파일의 경우 사용자에게 재생 불가 메시지를 보여주고 선택 Source에서 자동 삭제한다.|
| Post Condition | Source와 Listener 위치가 정해지고 3D sound가 재생된다. |
| Constraints | 3D Sound가 지원되는 HW 사용 |
| 평가 방법 | Source와 Listener 위치에 따라 소리가 재생됨을 확인한다. |
