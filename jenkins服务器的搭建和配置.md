```curl -O https://pkg.jenkins.io/debian/jenkins-ci.org.key```

```apt-key add jenkins-ci.org.key```

```sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'```

```sudo apt-get update```

```sudo apt-get install jenkins```

<br>

```sudo apt-get install software-properties-common```

```sudo add-apt-repository ppa:webupd8team/java```

```sudo apt-get update```

```sudo apt-get install oracle-java8-installer```

<br>
启动

```sudo /etc/init.d/jenkins start```

停止

```sudo /etc/init.d/jenkins stop```

配置文件

```/etc/default/jenkins```

<br>

```sudo aptitude -y install nginx```

```cd /etc/nginx/sites-available```

```sudo rm default ../sites-enabled/default```

```
/etc/nginx/sites-available/jenkins文件

upstream app_server {
    server 127.0.0.1:8080 fail_timeout=0;
}

server {
    listen 80;
    listen [::]:80 default ipv6only=on;
    server_name xxx.xxx.xxx.xxx;

    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;

        if (!-f $request_filename) {
            proxy_pass http://app_server;
            break;
        }
    }
}
```

```sudo ln -s /etc/nginx/sites-available/jenkins /etc/nginx/sites-enabled/```

```sudo service nginx restart```


```
访问xxx.xxx.xxx.xxx
解锁jenkins

cat /var/lib/jenkins/secrets/initialAdminPassword
```

```
github的配置

https://github.com/settings/tokens 
1.Generate new token
2.repo
  admin:repo_hook
3.保存生成的token

进入GitHub的工程 --> setting --> WebHooks&Services --> add webhook --> 输入jenkins的地址

系统管理 --> 系统设置 --> GitHub --> Add GitHub Sever
1. API URL: https://api.github.com，
2. Credentials点击Add添加，Kind选择Secret Text, Secret填github生成的access_token

点击TestConnection, 提示Credentials verified for user UUserName, rate limit: xxx, 则设置成功
```

```
add Credential
使用Username with password类型
填入github帐号和密码
```

```
github添加服务器的公钥

(jenkins-server)ssh-keygen
(jenkins-server)cat ~/.ssh/id_rsa.pub
(github)Settings->SSH and GPG keys->New SSH key

测试: ssh -T git@github.com
```

修改jenkins的运行权限
```gpasswd -a root jenkins```
```
/etc/default/jenkins

JENKINS_USER=root  
JENKINS_GROUP=root
```

```sudo service jenkins restart```

<br>

android sdk

```curl -O https://dl.google.com/android/repository/sdk-tools-linux-3859397.zip```

```unzip sdk-tools-linux-3859397.zip -d ~/workspace/```

gradle

```curl -O https://downloads.gradle.org/distributions/gradle-4.2-bin.zip```

```unzip gradle-4.2-bin.zip -d ~/workspace/```
