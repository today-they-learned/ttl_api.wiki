### ssh public 키 등록
- [ssh-keygen](https://git-scm.com/book/ko/v2/Git-%EC%84%9C%EB%B2%84-SSH-%EA%B3%B5%EA%B0%9C%ED%82%A4-%EB%A7%8C%EB%93%A4%EA%B8%B0)
- id_rsa.pub 파일과 함께 @shinkeonkim 에게 요청

### 배포 순서
(fabric 설정 전)

```bash
> cd ttl_api
> git pull origin main
> docker-compose up -d --build
> docker-compose restart web
```
