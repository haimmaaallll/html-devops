# HTML DevOps

Latihan deploy website statis pakai Docker dan Nginx.

## Tools
Git, GitHub, Docker, Nginx

## Cara menjalankan
```bash
git clone https://github.com/haimmaaallll/html-devops.git
cd html-devops
docker build -t web-gua .
docker run -d -p 3000:80 web-gua
```
Buka http://localhost:3000

## Yang dipelajari
- Bikin Dockerfile
- Build image dan jalanin container
- Port mapping
