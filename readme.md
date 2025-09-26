Hi i want to self host reverse geocoding, i want to deploy with docker

```
docker run -it \ -e PBF_URL=https://download.geofabrik.de/europe/germany-latest.osm.pbf \ -p 8080:8080 \ --name nominatim \ mediagis/nominatim:5.1
```

this file is : https://download.geofabrik.de/europe/germany-latest.osm.pbf 4.3GB

## prompt:

write a docker compose container for me https://github.com/mediagis/nominatim-docker/blob/master/howto.md check all the option here. Add those options which will help to reduce consumpison of resource. also i will use this only to reverse gecoading nothing else. and only in Germany

## run

```bash
# 1vCPU and 2GB RAM
docker compose up
# 2vCPU and 4GB RAM
docker compose -f docker-compose-2vcpu-4gb.yml up
```

## api endpoint

- http://localhost:8080/reverse?accept-language=en&lat=50.118091&lon=8.147202&format=json&addressdetails=1
- https://nominatim.openstreetmap.org/reverse?accept-language=en&lat=50.118091&lon=8.147202&format=json&addressdetails=1
