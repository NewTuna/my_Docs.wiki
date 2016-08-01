## Samba Install (Ubuntu 14.04 기준)

1. 삼바 설치
  * sudo apt-get install samba
  * ~~sudo apt-get install system-config-samba (GUI 삼바)~~

2. 삼바 사용자 등록
  * sudo smbpasswd -a <사용자명>
  * New SMB password 입력 및 재입력


3. 삼바설정파일 수정
  * sudo vim /etc/samba/smb.conf
  <pre>
  [samba]                      마운트해서 사용할 삼바명
  comment = samba              해당 삼바에 대한 설명
  path = /home/samba/my_repo   공유할 디렉토리 경로
  valid users = d1, d2         이용할수 있는 삼바 유저명
  pulbic = yes                 디렉토리 공유여부
  browseable = yes             디렉토리 탐색가능 여부
  writable = no                디렉토리 쓰기권한 여부
  read only = yes              디렉토리 읽기전용 여부
  guest ok = yes               디렉토리 익명접속 허용여부
  </pre>

4. 삼바재시작
  * sudo /etc/init.d/smbd restart

    > smbd stop/waiting <br/>
    > smbd start/running, process 327 <br/>

5. IP로 삼바접속</br></br></br>

## Reference

  > 해당 설정에도 Samba에 접속되지 않은 경우 다음과 같은 조치

6. SELinux(Security Enhanced Linux) 비활성
  <pre>
  cat /etc/selinux/config | grep ^SELINUX=  입력 후
  SELINUX=enforcing                         같이 출력되면 비활성화 시킴
  vi /etc/selinux/config                    입력 해서 다음과 같이 변경
  &nbsp; > #     disabled - No SELinux policy is loaded.
  &nbsp; > SELINUX=disabled
  &nbsp; > # SELINUXTYPE= can take one of these two values:
  setenforce 0                              실행
  </pre>

7. 포트(Port) 열기