# Traefik

Runs only Traefik. Start it first: `docker compose up -d` (creates the `traefik_public` network).

Each app stack joins that network and carries its own routing labels.

## Backend compose (`app` service)
```yaml
  app:
    networks: [default, traefik_public]
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.backend.rule=Host(`api.aoneteam.ir`)"
      - "traefik.http.routers.backend.entrypoints=websecure"
      - "traefik.http.routers.backend.tls.certresolver=letsencrypt"
      - "traefik.http.services.backend.loadbalancer.server.port=4000"
networks:
  traefik_public:
    external: true
```

## Frontend compose
```yaml
    networks: [default, traefik_public]
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.frontend.rule=Host(`aoneteam.ir`) || Host(`www.aoneteam.ir`)"
      - "traefik.http.routers.frontend.entrypoints=websecure"
      - "traefik.http.routers.frontend.tls.certresolver=letsencrypt"
      - "traefik.http.services.frontend.loadbalancer.server.port=3000"
networks:
  traefik_public:
    external: true
```
Remove any `ports:` publishing 4000/3000 on the VPS if you don't want them open directly.
