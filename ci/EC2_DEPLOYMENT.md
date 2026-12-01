운영 CI/CD의 진입점은 `.github/workflows/prod-ci.yml` 하나다. `main` 대상 PR은 기존 lint·포맷·의존성 보안·단위·API·컴파일 검사와 EC2 배포 헬퍼 테스트를 실행한다. `main` push는 같은 검증을 통과한 뒤 현재 커밋의 SHA 이미지를 운영에 배포한다. CI 파일만 바뀐 main 커밋에도 이 흐름을 적용하며, 별도 dev/CD/semantic-release 워크플로는 사용하지 않는다.

배포 대상은 계정 `549303709378`, 서울 `ap-northeast-2`, EC2 `i-0dc196ed9cd369899`로 고정한다. GitHub OIDC로 `STAR23_PROD_AWS_ROLE_ARN` 역할을 받아 `star23-prod-deploy-ai` SSM 문서를 호출한다. AWS OIDC 권한은 검증에 의존하는 배포 job에만 있으며, PR과 main 이외 브랜치에서는 배포 job을 실행하지 않는다. Actions에 SSH 키나 AWS 액세스 키를 저장하지 않는다.

실제 배포에는 저장소 변수 `STAR23_PRODUCTION_READY=true`와 운영자가 EC2에 활성화한 `/opt/star23/migration/production-enabled`가 모두 필요하다. 필요한 main PR의 승인·병합·검증이 끝날 때까지 운영 게이트를 닫아 둔다. 수동 운영 검증·배포 job도 main에서만 실행하며 기본 `mode=verify`, `image_tag=v4.3.1`은 기존 이미지 조회와 접근 검증만 수행한다. 검증 모드는 게이트가 닫혀 있어도 실행할 수 있고 이미지를 빌드하거나 컨테이너를 기동하지 않는다. 수동 `mode=deploy`는 입력 이미지 태그를 사용하지 않고 해당 실행의 `github.sha`를 배포한다.

`ci/ec2_release.py`는 기존 SHA 이미지를 재사용하며, 이미지가 없으면 커밋이 `origin/main`에 포함됐는지 확인한 뒤 기존 Dockerfile로 빌드하여 대상 계정 ECR에 게시한다. 배포는 태그를 해석한 불변 digest, 호스트 공용 잠금, 기존 보호된 런타임 설정과 상태 검사를 사용한다. AI의 기존 Alembic 마이그레이션을 컨테이너 교체 전에 실행한다. 상태 검사가 실패하면 이전 컨테이너 설정을 복구하지만, 스키마를 바꾼 DB 마이그레이션은 별도의 복구가 필요하다.

단위 CI에서는 삭제한 워크플로만 검사하던 다음 두 테스트를 정확한 node id로 제외한다. 나머지 앱 기능 테스트, 보안 검사와 같은 파일에 있는 ECS 마이그레이션 실행 테스트는 유지한다. 현재 EC2 배포 경계는 `python3 -m unittest discover -s ci/tests -p test_ec2_release.py -v`와 실제 main Actions 실행으로 검증한다.

- `tests/test_prod_cd_workflow.py::test_prod_cd_wires_migration_before_deploy_without_empty_steps`: 폐기한 ECS 운영 워크플로의 단계 이름과 순서 검사
- `tests/test_dev_cd_langfuse.py::test_each_deployment_refreshes_langfuse_before_migration_and_start`: 폐기한 DEV 워크플로의 배포 셸 검사

호스트 헬퍼는 운영자가 설치하며 GitHub 역할이 교체하지 않는다. `ci/ec2_deploy_host.py`를 변경하면 운영자의 설치·검증이 필요하다. 앱 소스, Dockerfile과 애플리케이션 의존성은 이 CI/CD 변경 범위에 포함하지 않는다.


## 배포 순서와 최신 소스 확인

운영 배포는 저장소별 concurrency 그룹에서 한 번에 하나씩 진행하며 `queue: max`로 대기 중 실행을 보존합니다. 실행이 잠금을 얻은 뒤 GitHub API로 현재 main SHA를 조회하고, 검증한 SHA와 다르면 배포를 중단합니다. 조회 실패도 배포 차단으로 처리합니다. BE·AI는 이미지 게시와 SSM 요청 직전에도 확인하며 FE는 단일 숫자 artifact ID를 확인하고 S3 게시 직전에 main을 다시 확인합니다. verify 모드는 기존 이미지와 AWS 대상에 대한 읽기 전용 검증을 유지합니다.

운영 게이트 활성화 전에는 세 PR의 필수 승인과 main 병합을 완료하고, OIDC 신뢰를 이 통합 워크플로의 main 경로로 제한해야 합니다. 폐기한 CD 워크플로의 과거 실행도 운영 역할을 사용할 수 없어야 합니다. 게이트 활성화 후에는 main 변경 시 테스트·빌드가 성공한 최신 SHA만 새 운영계정 549303709378에 자동 배포합니다.
