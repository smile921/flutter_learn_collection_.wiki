 
```bat

echo off
set names=KesbCliJni_L  ant  bpme  com.websuites.core  com.websuites.dao  com.websuites.esb.core  com.websuites.esb.plugins.http-utf-8  com.websuites.esb.plugins.kbpm  com.websuites.esb.plugins.kcbp  com.websuites.esb.plugins.kesb  com.websuites.esb.plugins.mybatis  com.websuites.esb.plugins.proc  com.websuites.esb.plugins.service  com.websuites.esb.repository  com.websuites.session  com.websuites.toolkit  com.websuites.utils.jar  com.websuites.web  com.websuites.web.servlet  com.websuites.web.servlet-utf-8  com.websuites.web.tag  com.websuites.webservice  concurrent   jspsmart  kcbpCliJni  kotc   ojdbc6_g  otc  otcp  otcp-rds  otcp-spm  otcp.jar  servlet  sqljdbc4
for %%a in (%names%) do (
  call:deployOnce %%a  1.2.0.svc
)
goto:eof 


rem 定义一个函数，传入名称 根据这个名称把当前目录下的 name - 1.2.0.svc.jar 以 com.kingdom 为groupId name 为artifactId 1.2.0.svc 为版本 上传到私服maven 仓库
Rem 主要用来改造 公司内部 ant 工程为 maven 工程
:deployOnce
echo off
echo deploy:deploy-file -DgroupId=com.kingdom -DartifactId=%1 -Dversion=%2 -Dpackaging=jar -Dfile=.\%1-%2.jar -DrepositoryId=nexus-releases -Durl=http://10.88.2.211:8081/nexus/content/repositories/thirdparty/

call mvn deploy:deploy-file -DgroupId=com.kingdom -DartifactId=%1 -Dversion=%2 -Dpackaging=jar -Dfile=.\%1-%2.jar -DrepositoryId=nexus-releases -Durl=http://10.88.2.211:8081/nexus/content/repositories/thirdparty/
echo off
goto:eof
```