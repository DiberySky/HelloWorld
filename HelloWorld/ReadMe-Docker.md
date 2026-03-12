docker build -t helloworld:1.0 .

docker run --rm -p 8080:8080 helloworld:1.0
docker run -d --name HelloWorld -p 8088:8080 helloworld:1.0

docker login --username=whcsh@qq.com crpi-r1sblabayt88fd5v.cn-hangzhou.personal.cr.aliyuncs.com

docker tag helloworld:1.0 crpi-r1sblabayt88fd5v.cn-hangzhou.personal.cr.aliyuncs.com/apromisedland/helloworld:1.0
docker push crpi-r1sblabayt88fd5v.cn-hangzhou.personal.cr.aliyuncs.com/apromisedland/helloworld:1.0

docker pull crpi-r1sblabayt88fd5v.cn-hangzhou.personal.cr.aliyuncs.com/apromisedland/helloworld:1.0
docker run -d --name helloworld -p 8089:8080 crpi-r1sblabayt88fd5v.cn-hangzhou.personal.cr.aliyuncs.com/apromisedland/helloworld:1.0
