GitHub 저장소에 변경 사항이 발생하면 Webhook을 통해 Jenkins가 자동으로 실행되어 Docker 이미지를 빌드하고 DockerHub에 업로드합니다. 이후 Jenkins는 프로젝트 EC2 서버에서 최신 이미지를 Pull하여 기존 컨테이너를 교체하고 변경된 애플리케이션을 즉시 실행합니다.

![image](https://github.com/user-attachments/assets/99a4759e-feef-4b55-9d4d-05f9cc8d095b)
