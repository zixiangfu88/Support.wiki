# 参考：https://www.jianshu.com/p/23844a64f21f
<p>1.首先查看ruby</a>的版本(目的:检测是否安装,因为pod是基于rudy安装的) <code>ruby -v</code></p>

<p>2.查看源(目的:检测rudy的源) <code>gem sources -l</code></p>

<p>3.移除源(目的:移除rudy自带的源) <code>gem sources --remove https://rubygems.org/</code></p>
<p>4.更换源(目的:替换成国内的源) <code>gem sources --add https://gems.ruby-china.com/</code></p>
<p>5.查看是否更新成功(目的:检测是否替换成功) <code>gem sources -l</code></p>
<p>6.安装cocoapod(目的:安装pod) <code>sudo gem install -n /usr/local/bin cocoapods</code></p>

<p>7.安装本地库(目的:下载pod第三方配置文件) <code>git clone https://github.com/CocoaPods/Specs.git ~/.cocoapods/repos/master</code></p>




# 安装rvm
命令行终端输入
### 1:
curl -L get.rvm.io | bash -s stable

### 2:
source ~/.bashrc
### 3:
source ~/.bash_profile 

### 4:
rvm -v

rvm安装完成

