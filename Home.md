### 网络安全入门文档（Python）
#### 1、ESP/TVM平台目录结构：
```
/
|___ opt
|   |___ nsfocus
|       |___ espc(平台根目录)
|           |___ conf(平台各种配置文件)
|           |___ deps(平台环境目录)
|           |___ ftp(ftp服务器跟目录)
|           |___ log(平台各种日志路径)
|           |___ majordomo(平台的一个Django项目文件夹)
|           |___ vulnerabilityApp(内含Flask、Tornado等框架搭建的一些服务)
```
#### 2、/opt/nsfocus/espc/majordomo项目结构
```
majordomo
|___ app(Django的App所在文件夹)
|___ bin(常用的一些可执行文件所在文件夹)
|___ conf(majordomo的配置文件所在文件夹)
|___ cron(对Linux平台的crontab进行配置的执行入口文件所在文件夹)
|___ majordomo
|   |___ settings.py(Django项目通用配置文件)
|   |___ urls.py(Django项目路由表：按照各个App划分路由段)
|   |___ wsgi.py(项目通过wsgi部署时的入口文件)
|___ utils(majordomo项目常用的工具包)
```
#### 3、/opt/nsfocus/espc/vulnerabilityApp目录结构
```
vulnerabilityApp
|___ conf(脆弱性相关功能的配置文件所在文件夹)
|___ tvm_celery.py(Celery异步任务工具模块)
|___ tvm_report(脆弱性报表模块所在文件夹)
|___ utils(vulnerabilityApp常用的工具包)
```
#### 4、/opt/nsfocus/espc/conf目录结构
```
conf
|___ nginx
|   |___ services-available(各服务占用的路由段配置文件所在文件夹)
|   |___ services-enabled(内含services-available中各配置文件的软链接)
|   |___ sites-available(个别特殊的需要绕过登录的接口路由段配置文件所在文件夹)
|   |___ sites-enabled(内含sites-available中各配置文件的软链接)
|___ service
|   |___ jdbc.properties(平台的通用配置文件之一)
|___ supervisor
|   |___ supervisord.conf(supervisor的配置文件)
|___ supervisord(各服务的supervisor配置文件所在文件夹)
|___ uwsgi(各服务的uwsgi配置文件所在文件夹)
注：
1、绝大部分Python服务都是依靠uwsgi+supervisor来管理的，uwsgi负责服务的进程守护，supervisor对各个uwsgi服务(或通过其他方式部署的服务)进行管理，统一启动/终止/重启
2、nginx的配置文件include的是各*-enabled文件夹，所以nginx的配置文件必须软链接到*-enabled文件夹下，否则不会生效
3、/opt/nsfocus/espc/conf/service/jdbc.properties这个文件中包含数据库端口/用户名/密码、redis端口/用户名/密码、平台IP等配置信息，较为常用
```
#### 5、在majordomo下创建一个Django App
##### Step1 创建App目录
```
 majordomo
|___ app
|   |___ huangyu_testt
|       |___ __init__.py
|       |___ urls.py
|       |___ views.py
```
##### Step2 编写视图函数views.py
```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
from django.http import JsonResponse
from majordomo.decorators import permit_rest_method


# Create your views here.
@permit_rest_method('GET')
def welcome(request):
    ret = dict(errCode=0, errMsg=request.GET)
    return JsonResponse(ret)
```
##### Step3 为视图函数配置路由
```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
from django.conf.urls import url, patterns


urlpatterns = patterns(
    'app.huangyu_test.views',
    url(r'^welcome/$', 'welcome')
)
```
##### Step4 将新的App加到majordomo中(majordomo/majordomo/settings.py)
```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
# 在settings.py文件中查找INSTALLED_APPS，在元组中添加‘app.huangyu_test’
INSTALLED_APPS = (
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'djcelery',
    'app.storage',
    'app.msgCenter',
    'app.geoIpMgr',
    'app.geoCityMgr',
    'app.nodeMgr',
    'app.reportTmplMgr',
    'app.systemMgr',
    'app.esNodeMgr',
    'app.redisMgr',
    'app.situationMgr',
    # new app
    'app.huangyu_test',
)
```
##### Step5 为新的App分配路由段(majordomo/majordomo/urls.py)
```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
from django.conf.urls import include, url, patterns


urlpatterns = [
    url(r'^storage/', include('app.storage.urls')),
    url(r'^msgCenter/', include('app.msgCenter.urls')),
    url(r'^nodeMgr/', include('app.nodeMgr.urls')),
    url(r'^geoIpMgr/', include('app.geoIpMgr.urls')),
    url(r'^geoCityMgr/', include('app.geoCityMgr.urls')),
    url(r'^cu/api/v1/', include('app.device.urls')),
    url(r'^api/v1/', include('app.cu_proxy.urls')),
    url(r'^reportTmplMgr/', include('app.reportTmplMgr.urls')),
    url(r'^systemMgr/', include('app.systemMgr.urls')),
    url(r'^esNodeMgr/', include('app.esNodeMgr.urls')),
    url(r'^redisMgr/', include('app.redisMgr.urls')),
    url(r'^api/v1/situationMgr/', include('app.situationMgr.urls')),
    # new url
    url(r'^huangyuTest/', include('app.huangyu_test.urls')),
]
```
##### Step6 将新的App分配的路由段配置到nginx中(/opt/nsfocus/espc/conf/nginx/services-available/huangyuTest.conf)
```
location ^~ /huangyuTest {
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    uwsgi_read_timeout 1800;
    uwsgi_send_timeout 600;
    include uwsgi_params;
    uwsgi_pass 127.0.0.1:8101;
}
```
##### Step7 为新的nginx配置文件建立软链接
```bash
ln -s /opt/nsfocus/espc/conf/nginx/services-available/huangyuTest.conf /opt/nsfocus/espc/conf/nginx/services-enabled/huangyuTest.conf
```
##### Step8 重启nginx
```bash
/etc/init.d/nginx restart
```
##### Step9 重启majordomo服务
###### 方法一：控制台命令重启
```bash
/opt/nsfocus/espc/deps/env/bin/supervisorctl -c /opt/nsfocus/espc/conf/supervisor/supervisord.conf -u espc -p what restart majordomo
```
###### 方法二：supervisor的WEB界面重启
访问http://服务器ip:8103 eg:http://10.65.128.135:8103
在弹出的窗口中填入用户名密码，espc:what
![登录supervisor](https://raw.githubusercontent.com/Secretyu/webSafe_doc_pictures/master/%E7%99%BB%E5%BD%95supervisor.png)
重启majordomo
![重启majordomo](https://github.com/Secretyu/webSafe_doc_pictures/raw/master/重启majordomo.png)
##### Step10 在接口测试工具中测试接口
先登录平台https://服务器ip eg: https://10.65.128.135
账户名密码需要视服务器而定，刚开始不知道可以问项目负责人
![登录平台](https://github.com/Secretyu/webSafe_doc_pictures/raw/master/登录平台.png)
访问https://服务器ip/pisces/test eg: https://10.65.128.135/pisces/test
![接口测试工具](https://github.com/Secretyu/webSafe_doc_pictures/raw/master/接口测试工具.png)
填写需要测试的url，选择请求方法，填写条件参数(header: json)和请求消息体(body: json)然后点击发送请求，查看响应数据
![接口测试](https://github.com/Secretyu/webSafe_doc_pictures/raw/master/接口测试.png)
##### Tips
1. 重启majordomo服务时，记得跟踪majordomo的服务日志

```bash
tailf /opt/nsfocus/espc/log/supervisor/majordomo.err
```
```log
SIGINT/SIGQUIT received...killing workers...
worker 1 buried after 1 seconds
worker 2 buried after 1 seconds
worker 3 buried after 1 seconds
worker 4 buried after 1 seconds
worker 5 buried after 1 seconds
goodbye to uWSGI.
[uWSGI] getting INI configuration from /opt/nsfocus/espc/conf/uwsgi/majordomo.ini
*** Starting uWSGI 2.0.11.2 (64bit) on [Wed Apr 24 15:19:43 2019] ***
compiled with version: 4.4.7 20120313 (Red Hat 4.4.7-16) on 03 November 2015 08:29:35
os: Linux-2.6.32-754.12.1.el6.x86_64 #1 SMP Tue Apr 9 14:52:26 UTC 2019
nodename: tvm-test
machine: x86_64
clock source: unix
pcre jit disabled
detected number of CPU cores: 40
current working directory: /opt/nsfocus/espc/bin
writing pidfile to /opt/nsfocus/espc/run/majordomo.pid
detected binary path: /opt/nsfocus/espc/deps/env/bin/uwsgi
setuid() to 569
chdir() to /opt/nsfocus/espc/majordomo
your processes number limit is 2048
your memory page size is 4096 bytes
 *** WARNING: you have enabled harakiri without post buffering. Slow upload could be rejected on post-unbuffered webservers ***
detected max file descriptor number: 65536
VirtualHosting mode enabled.
lock engine: pthread robust mutexes
thunder lock: enabled
uwsgi socket 0 bound to TCP address 0.0.0.0:8101 fd 3
Python version: 2.7.5 (default, Oct 29 2015, 11:30:55)  [GCC 4.4.7 20120313 (Red Hat 4.4.7-16)]
Python main interpreter initialized at 0x7b67b0
python threads support enabled
your server socket listen backlog is limited to 100 connections
your mercy for graceful operations on workers is 60 seconds
mapped 430032 bytes (419 KB) for 5 cores
*** Operational MODE: preforking ***
WSGI app 0 (mountpoint='') ready in 1 seconds on interpreter 0x7b67b0 pid: 26240 (default app)
*** uWSGI is running in multiple interpreter mode ***
spawned uWSGI master process (pid: 26240)
spawned uWSGI worker 1 (pid: 26262, cores: 1)
spawned uWSGI worker 2 (pid: 26263, cores: 1)
spawned uWSGI worker 3 (pid: 26264, cores: 1)
spawned uWSGI worker 4 (pid: 26265, cores: 1)
spawned uWSGI worker 5 (pid: 26266, cores: 1)
```
2. 代码中添加日志用已经编写好的统一打印日志的模块：Md_Debug
```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
from django.http import JsonResponse
from majordomo.decorators import permit_rest_method
from utils.logger import Md_Debug


# Create your views here.
@permit_rest_method('GET')
def welcome(request):
    ret = dict(errCode=0, errMsg=request.GET)
    Md_Debug.info('Welcome!')
    return JsonResponse(ret)
```
```bash
tailf /opt/nsfocus/espc/log/majordomo/majordomo.log
```
```log
(INFO) [2019-04-24 15:24:28,974] {app/huangyu_test/views.py:11} welcome - Welcome!
```
3. 数据库操作可以使用django.db.connection
```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
import traceback

from django.db import connection
from django.http import JsonResponse

from majordomo.decorators import permit_rest_method
from utils.logger import Md_Debug


# Create your views here.
@permit_rest_method('GET')
def welcome(request):
    Md_Debug.info('Welcome!')
    ret = dict(errCode=0, errMsg='')
    account_id = request.GET.get('accountId')
    select_sql = 'SELECT * FROM auth_user WHERE id >= %s'
    select_params = (int(account_id),)
    try:
        cursor = connection.cursor()
        cursor.execute(select_sql, select_params)
        row_data = cursor.fetchall()
        col_names = [desc[0] for desc in cursor.description]
        
        ret['errMsg'] = list()
        for row in row_data:
            obj_dict = dict()
            for index, value in enumerate(row):
                obj_dict[col_names[index]] = value
                
            ret['errMsg'].append(obj_dict)
    except:
        Md_Debug.error(traceback.format_exc())
    return JsonResponse(ret)
```
```json
{
    "errCode": 0,
    "errMsg": [
        {
            "name": "admin",
            "pwd_uptime": "2019-04-04T11:16:30.807",
            "id": 1,
            "phone": "",
            "pwd": "a85d1c492ccd48b1e250433b9241f0a8",
            "ip_range": "",
            "full_name": "管理员",
            "active": true,
            "group_id": 1,
            "email": "",
            "scan_range": ""
        },
        {
            "name": "yunshan",
            "pwd_uptime": "2019-04-18T09:17:14.269",
            "id": 12,
            "phone": "",
            "pwd": "a85d1c492ccd48b1e250433b9241f0a8",
            "ip_range": "",
            "full_name": "yunshan",
            "active": true,
            "group_id": 1,
            "email": "",
            "scan_range": ""
        },
        {
            "name": "liuyang",
            "pwd_uptime": "2019-04-16T17:06:49.259",
            "id": 11,
            "phone": "19923232323",
            "pwd": "a85d1c492ccd48b1e250433b9241f0a8",
            "ip_range": "",
            "full_name": "liuyang",
            "active": true,
            "group_id": 1,
            "email": "",
            "scan_range": ""
        }
    ]
}
```
#### 6、创建一个新的Flask项目(项目目录结构仅为个人编码习惯，不强制要求)
##### Step1 创建项目文件夹，创建项目入口文件
```
vulnerabilityApp
|___ tvm_haiTongSecurities
|   |___ __init__.py
|   |___ api.py
|   |___ util
|       |___ __init__.py
|       |___ constant.py
```
./api.py
```Python
#!/usr/bin/env/python
# -*- coding: utf-8 -*-
# ########################################################
# (C) 2000-2012 NSFOCUS Corporation. All rights Reserved #
# ########################################################
"""
Create on 2019年5月5日
@attention: 海通证券定制项目--服务总入口文件
@Author: HuangYu (huangyu2@intraos.nsfocus.com)
"""
import os
import sys

from flask import Flask
from flask_restful import Api

# logutils为脆弱性相关功能通用日志打印模块
# 该模块在/opt/nsfocus/espc目录下，先将环境变量加进sys.path中
try:
    from vulnerabilityApp.utils.logutils import getLogger
except ImportError:
    BASE_PATH = '/opt/nsfocus/espc'
    if BASE_PATH not in sys.path:
        sys.path.append(BASE_PATH)
    from vulnerabilityApp.utils.logutils import getLogger
from vulnerabilityApp.tvm_haiTongSecurities.util import constant

LOGGER_FILE = os.path.join(constant.LOG_DIR, 'tvm_haiTongSecurities.log')
LOGGER = getLogger(True, LOGGER_FILE, False)

app = Flask(__name__)
api = Api(app)


if __name__ == '__main__':
    LOGGER.info('Welcome!')
    app.run(host='0.0.0.0', port='51216', debug=False)

```
./util/constant.py
```Python
#!/usr/bin/env/python
# -*- coding: utf-8 -*-
# ########################################################
# (C) 2000-2012 NSFOCUS Corporation. All rights Reserved #
# ########################################################
"""
Create on 2019年05月05日
@attention: 海通证券定制项目（tvm_haiTongSecurities）中的全局变量
@Author: HuangYu (huangyu2@intraos.nsfocus.com)
"""
import os
import sys

try:
    from vulnerabilityApp.utils.logutils import LOG_HOME
except ImportError:
    BASE_PATH = '/opt/nsfocus/espc'
    if BASE_PATH not in sys.path:
        sys.path.append(BASE_PATH)
    from vulnerabilityApp.utils.logutils import LOG_HOME

# 项目日志根目录
# logutils中的LOG_HOME为/opt/nsfocus/espc/log/vulnerabilityApp
# 此处为我们新建的服务创建一个新的文件夹用于存放新服务的日志
LOG_DIR = os.path.join(LOG_HOME, 'tvm_haiTongSecurities')
if not os.path.exists(LOG_DIR):
    os.makedirs(LOG_DIR)
```
##### Step2 创建分模块文件夹，存放不同的模块代码
```
tvm_haiTongSecurities
|___ app (new)
|   |___ screen_api (new)
|       |___ __init__.py (new)
|       |___ api.py (new)
|___ util
|   |___ __init__.py
|   |___ constant.py
|___ __init__.py
|___ api.py
```
./app/screen_api/api.py
```Python
#!/usr/bin/env/python
# -*- coding: utf-8 -*-
# ########################################################
# (C) 2000-2012 NSFOCUS Corporation. All rights Reserved #
# ########################################################
"""
Create on 2019年05月05日
@attention: 海通证券定制项目，平台对接大屏接口
@Author: HuangYu (huangyu2@intraos.nsfocus.com)
"""
import json
import os
import sys
import time
import traceback

from flask import Flask, jsonify, request
from flask_restful import Api, abort, Resource

try:
    from vulnerabilityApp.utils.logutils import getLogger
except ImportError:
    BASE_PATH = '/opt/nsfocus/espc'
    if BASE_PATH not in sys.path:
        sys.path.append(BASE_PATH)
    from vulnerabilityApp.utils.logutils import getLogger

# vulnerabilityApp.common.error_code.BasicErrorCodes中定义了常用的错误码
from vulnerabilityApp.common.error_code import BasicErrorCodes as ErrCode
from vulnerabilityApp.tvm_haiTongSecurities.util import constant

app = Flask(__name__)
api = Api(app)

LOGGER_FILE = os.path.join(constant.LOG_DIR, 'tvm_haiTongSecurities.log')
LOGGER = getLogger(True, LOGGER_FILE, False)


class Welcome(Resource):
    """测试用接口"""
    def post(self):
        ret = dict(
            errCode=ErrCode.SUCCESS, errMsg='', requestId=int(time.time())
        )
        try:
            req_header = request.values
            req_body = json.loads(request.get_data())
            LOGGER.info('header: %s', list(req_header))
            LOGGER.info('body: %s', req_body)
            ret['errMsg'] = req_body
            for header_key in req_header:
                ret['errMsg'][header_key] = req_header.get(header_key)
            return jsonify(ret)
        except Exception as e:
            LOGGER.error(traceback.format_exc())
            ret['errCode'] = ErrCode.PROGRAM_INTERNAL_ERROR
            ret['errMsg'] = 'app internal error: %s' % str(e)
            abort(500, message=ret)


# 将添加路由的操作封装成一个方法，便于总入口文件调用，使得各模块能够依托于总入口文件创建的Flask服务统一管理
# 将各个模块拆分开来利于团队合作中减少团队成员之间的代码冲突
# 各个模块都可以拆分开来单独运行测试，最终部署又集合于统一的服务进行管理
def add_screen_api_resource(_api):
    _api.add_resource(Welcome, r'/haiTongSecurities/screenApi/Welcome')


if __name__ == '__main__':
    add_screen_api_resource(api)
    app.run(host='0.0.0.0', port=51216, debug=False)

```
##### Step3 将新的模块添加至项目总入口文件中
./api.py
```Python
#!/usr/bin/env/python
# -*- coding: utf-8 -*-
# ########################################################
# (C) 2000-2012 NSFOCUS Corporation. All rights Reserved #
# ########################################################
"""
Create on 2019年5月5日
@attention: 海通证券定制项目--服务总入口文件
@Author: HuangYu (huangyu2@intraos.nsfocus.com)
"""
import os
import sys

from flask import Flask
from flask_restful import Api

try:
    from vulnerabilityApp.utils.logutils import getLogger
except ImportError:
    BASE_PATH = '/opt/nsfocus/espc'
    if BASE_PATH not in sys.path:
        sys.path.append(BASE_PATH)
    from vulnerabilityApp.utils.logutils import getLogger
from vulnerabilityApp.tvm_haiTongSecurities.util import constant
# 在此处导入新模块加载路由的方法
from vulnerabilityApp.tvm_haiTongSecurities.app.screen_api.api import \
    add_screen_api_resource

LOGGER_FILE = os.path.join(constant.LOG_DIR, 'tvm_haiTongSecurities.log')
LOGGER = getLogger(True, LOGGER_FILE, False)

app = Flask(__name__)
api = Api(app)

# 此处给总服务的api加载新模块的路由
add_screen_api_resource(api)


if __name__ == '__main__':
    LOGGER.info('Welcome!')
    app.run(host='0.0.0.0', port='51216', debug=False)

```
##### Step4 创建SQL语句集中文件夹：dataview
```
tvm_haiTongSecurities
|___ app
|   |___ screen_api
|       |___ __init__.py
|       |___ api.py
|___ dataview (new)
|   |___ sql (new)
|       |___ postgresql (new)
|           |___ __init__.py (new)
|           |___ screen_api_sql.py (new)
|       |___ __init__.py (new)
|   |___ __init__.py (new)
|___ util
|   |___ __init__.py
|   |___ constant.py
|___ __init__.py
|___ api.py
```
./dataview/sql/postgresql/screen_api_sql.py (每个模块创建自己的SQL集中文件)
```Python
#!/usr/bin/env/python
# -*- coding: utf-8 -*-
# ########################################################
# (C) 2000-2012 NSFOCUS Corporation. All rights Reserved #
# ########################################################
"""
Create on 2019年 05月 06日
@attention: 海通证券定制项目平台对接模块，SQL语句集中
@Author: HuangYu (huangyu2@intraos.nsfocus.com)
"""

# 获取资产数
# SUM取出的数据到Python中是Decimal，Decimal无法json序列化，在此用 :: INT 转换为int
QUERY_ASSET_COUNT = """
SELECT
    SUM(CASE WHEN category = %s THEN 1 ELSE 0 END) :: INT AS host,
    SUM(CASE WHEN category = %s THEN 1 ELSE 0 END) :: INT AS web
FROM
    tbl_asset_info
WHERE uuid IN %s
"""

# 查询已修复的漏洞个数
QUERY_VULNER_COUNT = """
SELECT
    SUM(CASE WHEN v.threat_level = %%s THEN 1 ELSE 0 END) :: INT AS high,
    SUM(CASE WHEN v.threat_level = %%s THEN 1 ELSE 0 END) :: INT AS mid,
    SUM(CASE WHEN v.threat_level = %%s THEN 1 ELSE 0 END) :: INT AS low
FROM
    internal_app_tvm.asset_vuls AS av
    LEFT JOIN internal_app_tvm.%s AS v
    ON av.vul_id = v.vul_id
    LEFT JOIN internal_app_tvm.workflow AS w
    ON av.workflow = w.uuid
WHERE
    av.asset_uuid IN %%s
"""

# 处置单状态筛选条件
WORKFLOW_STATUS_FILTER = 'AND w.status = %s'

```
##### Step5 利用数据库接口连接数据库，对数据库进行操作
创建模块内部接口文件
```
tvm_haiTongSecurities
|___ app
|   |___ screen_api
|       |___ __init__.py
|       |___ api.py
|       |___ interface.py
|___ dataview
|   |___ sql
|       |___ postgresql
|           |___ __init__.py
|           |___ screen_api_sql.py
|       |___ __init__.py
|   |___ __init__.py
|___ util
|   |___ __init__.py
|   |___ constant.py
|___ __init__.py
|___ api.py
```
./app/screen_api/interface.py
```Python
#!/usr/bin/env/python
# -*- coding: utf-8 -*-
# ########################################################
# (C) 2000-2012 NSFOCUS Corporation. All rights Reserved #
# ########################################################
"""
Create on 2019年 05月 06日
@attention: 海通证券定制项目平台对接模块，内部接口
@Author: HuangYu (huangyu2@intraos.nsfocus.com)
"""
import json
import os
import sys
import traceback

# 在每个文件中都添加环境变量的原因是这样方便随时对单个文件进行测试，否则会出现找不到某一模块的问题
try:
    from vulnerabilityApp.utils.logutils import getLogger
except ImportError:
    BASE_PATH = '/opt/nsfocus/espc'
    if BASE_PATH not in sys.path:
        sys.path.append(BASE_PATH)
    from vulnerabilityApp.utils.logutils import getLogger
from vulnerabilityApp.conf.vconfig import FLOWSTATUS, PRODUCT
from vulnerabilityApp.tvm_haiTongSecurities.util import constant
from vulnerabilityApp.tvm_haiTongSecurities.dataview.sql.postgresql import (
    screen_api_sql
)
from vulnerabilityApp.utils.assetutil import query_asset
# 脆弱性相关模块通用数据库连接工具
from vulnerabilityApp.utils.dbtools import SchedDB
from vulnerabilityApp.vul_computer.vul_statistic import GroupViewGetter

LOGGER_FILE = os.path.join(constant.LOG_DIR, 'tvm_haiTongSecurities.log')
LOGGER = getLogger(True, LOGGER_FILE, False)


def get_asset_count(account_id, asset_uuids):
    """
    获取资产总数
    :param account_id: 用户id
    :param asset_uuids: 该用户可以看到的所有资产uuid
    """
    ret = dict(host=0, web=0)
    # 创建数据库连接
    conn = SchedDB.get_conn()
    try:
        if not asset_uuids:
            return ret

        select_sql = screen_api_sql.QUERY_ASSET_COUNT
        select_param = (constant.HOST, constant.WEB, tuple(asset_uuids))
        select_ret = conn.select(select_sql, select_param)

        ret = select_ret[0] if select_ret else dict(host=0, web=0)
        return ret
    except Exception as e:
        # 发生异常时将异常详细信息抛出给上级，在api接口处统一处理
        raise Exception(e), None, sys.exc_info()[2]
    # finally语句保证数据库连接能够正常关闭，切记不要落掉
    finally:
        conn.close()


def get_asset_risk(account_id):
    """
    获取资产风险值
    :param account_id: 用户id
    """
    ret = dict(host=0, web=0)
    try:
        attr_id = 1
        value_id = 'all'
        vulner_getter = GroupViewGetter(account_id, attr_id, value_id)
        group_vulner = vulner_getter.getClass()
        vulner_ret = group_vulner[2] if group_vulner[0] == 0 else dict()

        ret['host'] = vulner_ret[PRODUCT.TVM][constant.HOST][
            'vulpart'
        ][0] if isinstance(
            vulner_ret.get(PRODUCT.TVM), dict
        ) and isinstance(
            vulner_ret[PRODUCT.TVM].get(constant.HOST), dict
        ) and isinstance(
            vulner_ret[PRODUCT.TVM][constant.HOST].get('vulpart'),
            (tuple, list)
        ) and vulner_ret[PRODUCT.TVM][constant.HOST]['vulpart'] \
            else 0

        ret['web'] = vulner_ret[PRODUCT.TVM][constant.WEB][
            'vulpart'
        ][0] if isinstance(
            vulner_ret.get(PRODUCT.TVM), dict
        ) and isinstance(
            vulner_ret[PRODUCT.TVM].get(constant.WEB), dict
        ) and isinstance(
            vulner_ret[PRODUCT.TVM][constant.WEB].get('vulpart'),
            (tuple, list)
        ) and vulner_ret[PRODUCT.TVM][constant.WEB]['vulpart'] \
            else 0

        return ret
    except Exception as e:
        raise Exception(e), None, sys.exc_info()[2]


def get_vulner_count(account_id, asset_uuids, fixed=False):
    """
    获取漏洞总数
    :param account_id: 用户id
    :param asset_uuids: 该用户可以看到的所有资产uuid
    """
    null_vulner_count = dict(high=0, mid=0, low=0)
    ret = dict(host=null_vulner_count, web=null_vulner_count)
    conn = SchedDB.get_conn()
    try:
        if not asset_uuids:
            return ret

        select_param = [
            constant.HIGH_VULNER, constant.MID_VULNER, constant.LOW_VULNER,
            tuple(asset_uuids)
        ]
        if fixed:
            select_param.append(FLOWSTATUS.FIX)

        host_sql = screen_api_sql.QUERY_VULNER_COUNT \
            % constant.SYS_VULNER
        host_sql = host_sql + screen_api_sql.WORKFLOW_STATUS_FILTER \
            if fixed else host_sql
        select_ret = conn.select(host_sql, select_param)
        ret['host'] = select_ret[0] if select_ret else null_vulner_count

        web_sql = screen_api_sql.QUERY_VULNER_COUNT % constant.WEB_VULNER
        web_sql = web_sql + screen_api_sql.WORKFLOW_STATUS_FILTER \
            if fixed else web_sql
        select_ret = conn.select(web_sql, select_param)
        ret['web'] = select_ret[0] if select_ret else null_vulner_count
        return ret
    except Exception as e:
        raise Exception(e), None, sys.exc_info()[2]
    finally:
        conn.close()


def get_screen_info(account_id):
    """
    获取大屏数据
    :param account_id: 用户id
    """
    ret = dict()
    asset_uuids = query_asset.get_asset_uuid_by_user(account_id)
    ret['assetCount'] = get_asset_count(account_id, asset_uuids)
    ret['vulnerCount'] = get_vulner_count(account_id, asset_uuids)
    ret['risk'] = get_asset_risk(account_id)
    ret['fixedVulnerCount'] = get_vulner_count(
        account_id, asset_uuids, fixed=True
    )
    return ret


if __name__ == '__main__':
    try:
        test_account = 1
        screen_info = get_screen_info(test_account)
        print json.dumps(screen_info)
    except Exception as e:
        traceback.print_exc()

```
./app/screen_api/api.py
```Python
#!/usr/bin/env/python
# -*- coding: utf-8 -*-
# ########################################################
# (C) 2000-2012 NSFOCUS Corporation. All rights Reserved #
# ########################################################
"""
Create on 2019年05月05日
@attention: 海通证券定制项目，平台对接大屏接口
@Author: HuangYu (huangyu2@intraos.nsfocus.com)
"""
import json
import os
import sys
import time
import traceback

from flask import Flask, jsonify, request
from flask_restful import Api, abort, Resource

try:
    from vulnerabilityApp.utils.logutils import getLogger
except ImportError:
    BASE_PATH = '/opt/nsfocus/espc'
    if BASE_PATH not in sys.path:
        sys.path.append(BASE_PATH)
    from vulnerabilityApp.utils.logutils import getLogger

from vulnerabilityApp.common.error_code import BasicErrorCodes as ErrCode
from vulnerabilityApp.tvm_haiTongSecurities.app.screen_api.interface import (
    get_screen_info
)
from vulnerabilityApp.tvm_haiTongSecurities.util import constant

app = Flask(__name__)
api = Api(app)

LOGGER_FILE = os.path.join(constant.LOG_DIR, 'tvm_haiTongSecurities.log')
LOGGER = getLogger(True, LOGGER_FILE, False)


class Welcome(Resource):
    """测试用接口"""
    def post(self):
        ret = dict(
            errCode=ErrCode.SUCCESS, errMsg='', requestId=int(time.time())
        )
        try:
            req_header = request.values
            req_body = json.loads(request.get_data())
            LOGGER.info('header: %s', list(req_header))
            LOGGER.info('body: %s', req_body)
            ret['errMsg'] = req_body
            for header_key in req_header:
                ret['errMsg'][header_key] = req_header.get(header_key)
            return jsonify(ret)
        except Exception as e:
            LOGGER.error(traceback.format_exc())
            ret['errCode'] = ErrCode.PROGRAM_INTERNAL_ERROR
            ret['errMsg'] = 'app internal error: %s' % str(e)
            abort(500, message=ret)


class ScreenApi(Resource):
    """获取资产个数"""
    def get(self):
        ret = dict(
            errCode=ErrCode.SUCCESS, errMsg='', requestId=int(time.time())
        )
        try:
            account_id = request.args.get('accountId')
            ret['errMsg'] = get_screen_info(account_id)
            return jsonify(ret)
        except Exception as e:
            LOGGER.error(traceback.format_exc())
            ret['errCode'] = ErrCode.PROGRAM_INTERNAL_ERROR
            ret['errMsg'] = 'app internal error: %s' % str(e)
            abort(500, message=ret)


def add_screen_api_resource(_api):
    _api.add_resource(Welcome, r'/haiTongSecurities/screenApi/Welcome')
    _api.add_resource(ScreenApi, r'/haiTongSecurities/screenApi')


if __name__ == '__main__':
    add_screen_api_resource(api)
    app.run(host='0.0.0.0', port=51216, debug=False)

```
##### Step6 创建uwsgi配置文件，利用uwsgi部署Flask项目
/opt/nsfocus/espc/conf/uwsgi/tvm-haiTongSecurities.ini
```ini
[uwsgi]
uid=root
pid=root
socket = 0.0.0.0:8239 // 选择一个未被占用的端口
master = true       //主进程
vhost = true        //多站模式
#no-site = true      //多站模式时不设置入口模块和文件
workers = 5         //子进程数
listen = 1024
reload-mercy = 10
vacuum = true      //退出、重启时清理文件
max-requests = 1000
limit-as = 4096
buffer-size = 3000
close-on-exec = true
close-on-exec2 = true
pythonpath = /opt/nsfocus/espc
pythonpath = /opt/nsfocus/espc/deps/env/lib/python2.7/site-packages
module = vulnerabilityApp.tvm_haiTongSecurities.api // 项目的总入口文件
callable = app
pidfile = /opt/nsfocus/espc/run/tvm-haiTongSecurities.pid
```
可以利用uwsgi先测试项目启动是否正常
```bash
/opt/nsfocus/espc/deps/env/bin/uwsgi /opt/nsfocus/espc/conf/uwsgi/tvm-haiTongSecurities.ini
```
```log
[uWSGI] getting INI configuration from /opt/nsfocus/espc/conf/uwsgi/tvm-haiTongSecurities.ini
*** Starting uWSGI 2.0.11.2 (64bit) on [Tue May  7 21:02:34 2019] ***
compiled with version: 4.4.7 20120313 (Red Hat 4.4.7-16) on 03 November 2015 08:29:35
os: Linux-2.6.32-431.el6.x86_64 #1 SMP Fri Nov 22 03:15:09 UTC 2013
nodename: 128dot102
machine: x86_64
clock source: unix
pcre jit disabled
detected number of CPU cores: 16
current working directory: /root
writing pidfile to /opt/nsfocus/espc/run/tvm-haiTongSecurities.pid
detected binary path: /opt/nsfocus/espc/deps/env/bin/uwsgi
*** WARNING: you are running uWSGI as root !!! (use the --uid flag) ***
your processes number limit is 256708
limiting address space of processes...
your process address space limit is 4294967296 bytes (4096 MB)
your memory page size is 4096 bytes
detected max file descriptor number: 655360
VirtualHosting mode enabled.
lock engine: pthread robust mutexes
thunder lock: disabled (you can enable it with --thunder-lock)
uwsgi socket 0 bound to TCP address 0.0.0.0:8239 fd 3
Python version: 2.7.5 (default, Oct 29 2015, 11:30:55)  [GCC 4.4.7 20120313 (Red Hat 4.4.7-16)]
*** Python threads support is disabled. You can enable it with --enable-threads ***
Python main interpreter initialized at 0x8766e0
your server socket listen backlog is limited to 1024 connections
your mercy for graceful operations on workers is 60 seconds
mapped 430032 bytes (419 KB) for 5 cores
*** Operational MODE: preforking ***
added /opt/nsfocus/espc/ to pythonpath.
added /opt/nsfocus/espc/deps/env/lib/python2.7/site-packages/ to pythonpath.
WSGI app 0 (mountpoint='') ready in 9 seconds on interpreter 0x8766e0 pid: 22289 (default app)
*** uWSGI is running in multiple interpreter mode ***
spawned uWSGI master process (pid: 22289)
spawned uWSGI worker 1 (pid: 22733, cores: 1)
spawned uWSGI worker 2 (pid: 22734, cores: 1)
spawned uWSGI worker 3 (pid: 22737, cores: 1)
spawned uWSGI worker 4 (pid: 22738, cores: 1)
spawned uWSGI worker 5 (pid: 22739, cores: 1)
```
##### Step7 创建supervisor配置文件，利用supervisor管理uwsgi进程
/opt/nsfocus/espc/conf/supervisord/tvm-haiTongSecurities.conf
```conf
[program:tvm-haiTongSecurities]
environment=PYTHONPATH="/opt/nsfocus/espc/deps/env/lib/python2.7/site-packages:/opt/nsfocus/espc/vulnerabilityApp/"
directory=/opt/nsfocus/espc/vulnerabilityApp/
command=/opt/nsfocus/espc/deps/env/bin/uwsgi /opt/nsfocus/espc/conf/uwsgi/tvm-haiTongSecurities.ini
stdout_logfile=/opt/nsfocus/espc/log/supervisor/tvm-haiTongSecurities.log
stderr_logfile=/opt/nsfocus/espc/log/supervisor/tvm-haiTongSecurities.err
user=root
numprocs=1
process_name=%(program_name)s
autostart=true
autorestart=true
startsecs=10
stopwaitsecs=10
stopsignal=KILL
stopasgroup=true
killasgroup=true
exitcodes=1,2
stdout_logfile_maxbytes=20MB
stdout_logfile_backups=5
stderr_logfile_maxbytes=10MB
stderr_logfile_backups=5
```
##### Step8 重载supervisor
```Bash
/opt/nsfocus/espc/deps/env/bin/supervisorctl -c /opt/nsfocus/espc/conf/supervisor/supervisord.conf -u espc -p what reload
```
```log
Restarted supervisord
```
```Bash
/opt/nsfocus/espc/deps/env/bin/supervisorctl -c /opt/nsfocus/espc/conf/supervisor/supervisord.conf -u espc -p what status
```
```log
celery                           RUNNING   pid 9538, uptime 2 days, 1:54:28
intelligence                     RUNNING   pid 9535, uptime 2 days, 1:54:28
majordomo                        RUNNING   pid 9537, uptime 2 days, 1:54:28
monitor                          RUNNING   pid 9565, uptime 2 days, 1:54:28
node-manager                     RUNNING   pid 9545, uptime 2 days, 1:54:28
tvm-bvsMgr                       RUNNING   pid 9532, uptime 2 days, 1:54:28
tvm-celery                       RUNNING   pid 9534, uptime 2 days, 1:54:28
tvm-device                       RUNNING   pid 9539, uptime 2 days, 1:54:28
tvm-haiTongSecurities            RUNNING   pid 14172, uptime 2:02:07
tvm-logStatistics                RUNNING   pid 9541, uptime 2 days, 1:54:28
tvm-monitor                      RUNNING   pid 9553, uptime 2 days, 1:54:28
tvm-service                      RUNNING   pid 9556, uptime 2 days, 1:54:28
tvm-taskMgr                      RUNNING   pid 9544, uptime 2 days, 1:54:28
tvm-thirdParty                   RUNNING   pid 9530, uptime 2 days, 1:54:28
tvm-vulnMgr                      RUNNING   pid 9543, uptime 2 days, 1:54:28
tvm-vulnUpdate                   RUNNING   pid 9528, uptime 2 days, 1:54:28
tvm-vulnerability                RUNNING   pid 9536, uptime 2 days, 1:54:28
tvm-webMonitor                   RUNNING   pid 9533, uptime 2 days, 1:54:28
tvm-websafeNscloudSync           RUNNING   pid 9531, uptime 2 days, 1:54:28
userMgr                          RUNNING   pid 17724, uptime 2 days, 1:52:28
zookeeper                        RUNNING   pid 9542, uptime 2 days, 1:54:28
```
重启服务命令
```Bash
/opt/nsfocus/espc/deps/env/bin/supervisorctl -c /opt/nsfocus/espc/conf/supervisor/supervisord.conf -u espc -p what restart tvm-haiTongSecurities
```
查看服务启动日志：
```Bash
tailf /opt/nsfocus/espc/log/supervisor/tvm-haiTongSecurities.err
```
##### Step9 配置Nginx
/opt/nsfocus/espc/conf/nginx/services-available/tvm-haiTongSecurities.conf
```conf
location ^~ /haiTongSecurities {
    include uwsgi_params;
    uwsgi_pass 127.0.0.1:8239;
    client_max_body_size 500M;
    uwsgi_read_timeout 1800;
    uwsgi_send_timeout 1800;

}
```
建立软链接
```Bash
ln -s /opt/nsfocus/espc/conf/nginx/services-available/tvm-haiTongSecurities.conf /opt/nsfocus/espc/conf/nginx/services-enabled/tvm-haiTongSecurities.conf
```
重启Nginx
```Bash
/etc/init.d/nginx restart
```
```log
停止 nginx：                                               [确定]
正在启动 nginx：                                           [确定]
```
##### Step10 利用接口测试工具测试新添加的接口
见5.Step10