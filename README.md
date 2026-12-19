# AtomDesk · Windows x64

**[AtomDesk 0.9.2 ZIP 다운로드 · Download · Baixar](https://github.com/wparkbr/AtomDesk-Releases/raw/refs/heads/main/AtomDesk-Windows-x64-0.9.2.zip)**

### 2026-12-19 배포 재개

Microsoft가 제출한 0.9.2 ZIP을 **Not malware**(악성코드 아님)로 최종 판정하고 기존 탐지를 제거했습니다. 원본 ZIP과 내부 실행 파일을 Microsoft Defender 보안 인텔리전스 1.467.72.0으로 각각 다시 검사해 위협이 발견되지 않았습니다. 이전 경고가 계속되면 Windows 보안에서 보호 업데이트를 확인하세요. 차단이 계속되면 실행을 중단하고 예외를 추가하지 마세요.

## 기존 공유 드라이브 자동 인식

ZIP을 풀어 **AtomDesk.exe**를 실행하거나 기존 앱에서 업데이트하세요. 0.9.2를 처음 열면 현재 Windows 사용자에게 저장된 공유 드라이브 중 같은 개인망에서 확인한 항목을 원래 문자 그대로 **로그인 시 자동 연결**에 등록합니다. 폴더를 하나씩 체크할 필요가 없습니다. Windows는 로그인 20초 뒤에 재연결 도구를 실행합니다.

- **0.8.1 이상**은 앱을 실행하면 새 버전을 자동으로 확인합니다. **업데이트하고 다시 열기**를 누르세요. 상단 버전 버튼으로 다시 확인할 수 있습니다.
- **0.8.0 이하**는 위 ZIP을 직접 내려받으세요.
- 이미 등록된 드라이브와 임시 연결은 그대로 둡니다. 확인이 보류된 항목은 다음에 앱을 열면 다시 확인합니다.
- 이전 버전은 개별 해제 기록을 남기지 않아 과거에 끈 드라이브도 포함될 수 있습니다. 제외하려면 **공유 폴더 및 프린터 연결**에서 해당 폴더를 선택하고 **로그인 시 자동 연결**을 끈 뒤 적용하세요. 다음 실행 때 다시 등록되지 않습니다.

자동 연결은 현재 사용자의 Windows 작업 스케줄러에 등록됩니다. 도구와 설정은 사용자 폴더 안의 AtomDesk 폴더에 저장됩니다. 지정한 개인망과 어댑터에서만 선택한 드라이브를 확인합니다. 공유 PC가 켜져 있고 접근 권한이 있어야 합니다. 아톰데스크는 암호를 저장하지 않습니다.

## English

Downloads and updates resumed on 2026-12-19. Microsoft classified the submitted 0.9.2 ZIP as **Not malware** and removed the detection. We scanned the original ZIP and its executable separately with Defender 1.467.72.0 and found no threats. If a warning persists, update Defender and leave blocked files blocked.

Extract the ZIP and run **AtomDesk.exe**. From version 0.8.1, open the app and select **Update and reopen** when prompted. For older versions, download the ZIP above. On first launch, 0.9.2 automatically enables **Reconnect at sign-in** for saved SMB drives verified on your local private network. Older versions did not record individual opt-outs. Clear the option and apply to exclude a folder. A per-user Windows task runs a small helper 20 seconds after sign-in and exits after checking the selected drives.

## Português

Retomamos os downloads e as atualizações em 19/12/2026. A Microsoft classificou o ZIP enviado da versão 0.9.2 como **Not malware** e removeu a detecção. Verificamos o ZIP original e o executável separadamente com o Defender 1.467.72.0 e não encontramos ameaças. Se o aviso persistir, atualize o Defender e mantenha o arquivo bloqueado.

Extraia o ZIP e abra **AtomDesk.exe**. A partir da versão 0.8.1, abra o aplicativo e clique em **Atualizar e reabrir** quando solicitado. Para versões anteriores, baixe o ZIP acima. Ao abrir a versão 0.9.2 pela primeira vez, o aplicativo ativa **Reconectar ao entrar** para as unidades SMB salvas e verificadas na rede privada local. As versões anteriores não registravam a desativação individual. Desmarque a opção e aplique para excluir uma pasta. Uma tarefa do Windows executa um auxiliar 20 segundos após o login. Ele verifica as unidades selecionadas e fecha.

Windows x64 · .NET Framework 4.8 · Microsoft Edge WebView2 Runtime

실행 파일에는 Windows 코드 서명이 없습니다. 앱은 업데이트 정보의 서명과 ZIP 및 실행 파일의 해시를 검증합니다.

ZIP SHA-256 `C3B5E958F0BC8DDEBB48CE305DC32CACCA5357522BEF3FB83A0DB978F06A0ACE`

Made by Atom Solutions
