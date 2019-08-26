``查看本地镜像：docker images 
``查询docker公有仓库的镜像：docker search 需要的镜像名 
``选择仓库的镜像拉取：docker pull 镜像名（不指定具体名字会拉取最新版本） 
``查看镜像的详细信息：docker inspect <镜像ID> 
#创建镜像 
##三种创建方式 
·基于已有的镜像容器创建：pause是否暂停容器 
	docker commit -a <作者> -m <提交信息> --pause=true 
·基于本地模板导入： 
	sudo cat <tar.gz> | docker import - <name>:<tag> 
	压缩模板下载地址：https://openvz.org/Download/template/precreated 
·使用Dockerfile配置 
##实例化一个容器 
·方式一（/bin/bash伪终端，如果这个系统没有bash就用sh，通常sh更保险） 
	查看镜像：docker images 
	进入容器：docker run -it ID /bin/bash 
	基于这个容器创建镜像：docker commit -a "TEST" -m "new images" 当前ID 起个新的镜像名 
	还可再进入到这个新的镜像中：docker run -it ID /bin/bash 
	推出这个子容器：exit 
·方式二 
	基于提前准备的压缩包创建一个镜像：cat debian-7.0-x86_64.tar.gz | docker import - debian:1.0 
	进入容器：docker run -it ID /bin/bash 
#存出\载入镜像 
##存出镜像：把镜像打tar包输出到本地 
	·指令：docker save -o 输出名.tar <镜像名/镜像ID>:<tag> 
	·示例： 
		查看当前本地镜像：docker images 
		输出包：docker save -o testimage.tar testimage:latest 
		查看文件：ls    （会看到testimage.tar这个文件） 
##载入镜像：把本地.tar文件载入到镜像中 
	·指令：docker load --input/< **.tar 
	·示例： 
		查看镜像：docker images 
		删除testimage的镜像：docker rmi -f 镜像ID 
		查看本地系统文件：ls 
		还原成docker镜像：docker load --input/< testimage.tar 
		查看镜像：docker images（发现testimage的镜像又出现了） 
#上传镜像：先必须在docker的镜像网站上注册个账号accountName(账号名) 
	·指令： 
		docker tag <ID> <账号名>/<镜像名>:<tag> 
		docker push <账号名>/<镜像名>:<tag> 
	·登录docker系统：docker login   （提示输入密码和邮箱） 
	·打一个tag标签：docker tag <ID> <accountName>/<imageName>:<tag> 
	·push：docker push <accountName>/<imageName>:<tag> 
#创建并启动容器： 
	·创建容器：docker create -it <name>:<tag> 
	·启动容器：docker start <ID> 
	·查看容器： 
		docker ps 
		docker ps -l 
	·创建并启动容器：-it(使用伪终端+前台执行) 
		docker run -it <ID> /bin/sh 
	·守护态运行：引号中是容器启起来要执行的命令，示例为1秒钟打印一次hello world 
		docker run -d <ID> /bin/sh -c 'while true;do echo hello world;sleep 1;done' 
	
#终止\进入\删除容器  
	·终止容器：docker stop <ID> 
	·进入容器：docker exec -it <ID> /bin/bash 
		查看线程：ps -ef 
	·删除容器：docker rm -f <ID> 
#导入\导出容器 
	·容器导出：docker export <ID> > **.tar 
	·容器导入：(此时其实导入后是一个镜像) 
		cat **.tar |docker import - <newName>:<tag> 
		docker run -it <ID> /bin/sh 
#搭建私有仓库 
	·公有库拉取一个仓库到本地：docker pull registry  （这也是一个镜像） 
	·启动私有库：-d指后台执行，-v挂载指将公有库与本地链接上，前面是本地文件系统挂载点后面是容器系统挂载点，-p容器端口与宿主机端口映射，前面是宿主机端口后面是容器端口，name是仓库名，前面是私有仓库名后面是公有仓库名 
		docker run -d -v /opt/registry:var/lib/registry -p 5000:5000 --restart=always --name registry  registry:latest 
	·浏览器访问：http://<IP地址>：5000/v2/_catalog 
	·推送镜像到私有库：可参考公有库的推送方式 
		
#配置网络  
##-P随机端口：docker run -d -P training/webapp python app.py 
##-p指定端口 
	·映射多有ip： 
		docker run -d -p 5000:5000 --name web training/webapp python app.py 
	·映射指定ip和端口 
		docker run -d -p 127.0.0.1:9000:5000 --name web training/webapp python app.py 
	·和-P一样 
`		docker run -d -p 127.0.0.1::5000 --name web training/webapp python app.py 
	·查看映射端口配置 
		docker port 

