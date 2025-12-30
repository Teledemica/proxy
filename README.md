#setup proxy

1, pull proxy from github. https://github.com/sriver/proxy

2, $cd proxy

3, $docker network create --driver bridge shared

4, $docker-compose up -d --build
