# Redroid Deploy (rk3588 armbian vendor kernel 6.1.115 fix)

## NOTE

`cnflysky/redroid-rk3588:lineage-20` was updated and now is able to support armbian vendor kernel 6.1.115. (2026/02)

## ~~1. Preparation~~ (You don't need to do it if you are using latest `cnflysky/redroid-rk3588:lineage-20`)

## 2. Docker Compose Config
```yaml
services:
  redroid:
    #image: redroid/redroid:14.0.0-latest
    #image: iceblacktea/redroid-arm64:12.0.0-250116
    image: cnflysky/redroid-rk3588:lineage-20
    container_name: redroid
    privileged: true
    restart: unless-stopped
    
    ports:
      - "5555:5555"
        #- "50100:50000-50100/udp"
    volumes:
      - ./data:/data
    command:
      - androidboot.redroid_gpu_mode=mali

      - androidboot.redroid_width=2560
      - androidboot.redroid_height=1440
      - androidboot.redroid_fps=60
      - ro.build.characteristics=tablet
      #- androidboot.redroid_magisk=1
      - androidboot.use_memfd=true
    networks:
      - redroid-net
  webscreen:
    image: dukihiroi/webscreen:latest
    container_name: webscreen
    restart: unless-stopped
    network_mode: host
    volumes:
      - /dev/bus/usb:/dev/bus/usb
    environment:
      # - PORT=8079
      - PIN=123456


networks:
  redroid-net:
    driver: bridge

```

## 3. Enjoy!
```bash
docker compose up -d
```
Then visit `<your server ip>:8079`, and connect `127.0.0.1:5555`
