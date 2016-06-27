# 一个github账号，2台电脑共用方法
### 一个电脑是windows,一个电脑是mac
1. 生成mac的ssh key和pc的ssh key.

   ####mac 默认key:
          sudo ssh-keygen -t rsa -f ~/.ssh/id_rsa -C "yidongwuxian@sina.com"
   ####pc的工作key:
          ssh-keygen -t rsa -f ~/.ssh/id_rsa_work -C "yidongwuxian@sina.com"

2. ####查看两个pub复制粘贴到github的ssh keys里.

           cat ~/.ssh/id_rsa.pub
           cat ~/.ssh/id_rsa_work.pub

3. ####默认SSH只会读取id_rsa，所以为了让SSH识别新的私钥，需要将其添加到SSH agent

            sudo ssh-add ~/.ssh/id_rsa_work
            ps:      ssh-add -l                                   //查看所有的ssh agent
                     ssh-add -d ~/.ssh/id_rsa_work               //删除对应的ssh  agent

4. ####在 ~/.ssh/下配置config,(没有新建一个config)

 `Host github.com
  HostName github.com
  IdentityFile ~/.ssh/id_rsa`

  `Host github_work
  HostName github.com
  IdentityFile ~/.ssh/id_rsa.work`

5. ####测试远程连接github

   ######`ssh -T git@github.com`
  Hi yidongwuxian! You've successfully authenticated, but GitHub does not provide shell access.(连接github成功！)

  ######`ssh -T git@github_work`
  Hi yidongwuxian! You've successfully authenticated, but GitHub does not provide shell access.(连接github成功！)

6. ####全局配置下用户名密码
  `git config --global user.name "yidongwuxian" && git config --global user.email "yidongwuxian@sina.com"`

7. ####git clone 项目：

      工作key clone 项目要用：

   `git clone git@github_work:yidongwuxian/etc.git`
   
      默认key clone 项目要用：

   `git clone git@github.com:yidongwuxian/etc.git`

8. ####添加本地代码
   `git add .`            //添加全部代码
   `git add xx.js`        //添加具体代码

9. ####查看实时状态
   `git status`

10. ####提交代码到暂存区
   git commit -m "描述本次提交的代码简介"

11. ####同步下远程服务器代码
   `git pull`

12. ####推送代码到远程服务器（github）
   `git push origin master`

13. ####查看分支
   `git branch`

14. ####创建分支
   `git branch xy`      //xy是分支名称

15. ####切换分支
   `git checkout xy`

16. ####删除分支
   `git branch -D xy`
 