Role Name
=========

Ansible-Galaxy에 업로드한 간단한 role
설치된 특정 패키지의 서비스를 종료, 방화벽에 등록된 서비스 내림, 패키지 삭제로 이어지는 task입니다.

Requirements
------------

이 role은 앤서블을 사용하는 시스템에 특별한 사전 요구사항이 없습니다. 앤서블이 설치되어 있고 관리 대상 호스트에 접근 가능한 환경이면 충분합니다.

Role Variables
--------------

이 역할에서 사용 가능한 변수는 다음과 같습니다.

+ package_name: (필수) 삭제할 특정 패키지의 이름을 정의합니다.

+ service_name: (필수) 종료하고 비활성화할 서비스의 이름을 정의합니다.

+ firewall_service_name: (선택 사항) 방화벽에서 제거할 서비스의 이름을 정의합니다. 이 변수가 설정되지 않으면 방화벽 관련 태스크는 건너뜁니다.

Dependencies
------------

이 역할은 앤서블 갤럭시(Ansible Galaxy)의 다른 역할에 의존하지 않습니다.

Example Playbook
----------------

역할 사용 방법에 대한 예시(예를 들어, 매개변수로 변수를 전달하는 방법)를 포함하면 사용자에게 큰 도움이 됩니다.:
```yaml
- name: 방화벽 포트 제거
  ansible.posix.firewalld:
    service: "{{ item }}"
    permanent: true
    immediate: true
    state: disabled
  loop: "{{ fw_svcs }}"
  ignore_errors: true
```
License
-------

이 역할은 BSD 라이선스를 따릅니다.

Author Information
------------------

작성자: 고민수
