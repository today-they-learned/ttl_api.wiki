### ssh public 키 등록
- [ssh-keygen](https://git-scm.com/book/ko/v2/Git-%EC%84%9C%EB%B2%84-SSH-%EA%B3%B5%EA%B0%9C%ED%82%A4-%EB%A7%8C%EB%93%A4%EA%B8%B0)
- id_rsa.pub 파일과 함께 @shinkeonkim 에게 요청

### 배포 순서
(fabric 설정 전)

aws ec2 ssh 통해 접속

```bash
> cd ttl_api
> git pull origin main
> docker-compose up -d --build
> docker-compose restart web
```

### 다시 배포 EC2 설정할 경우
- 보완 그룹(22, 80 포트 설정)
- `sudo apt update`, `sudo apt upgrade`
- [docker, docker-compose 설치(EC2 환경에 맞추어서 잘..)](https://hcnam.tistory.com/25)
- `git clone https://github.com/today-they-learned/ttl_api.git`
- `.env` 파일 생성
- `docker-compose up -d --build`
