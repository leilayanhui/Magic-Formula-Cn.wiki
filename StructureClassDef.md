# 文件结构、类和函数
## 文件结构
```
magic-formula
  ├──app/
  │   ├── templates/  模板、HTML文件
  │   ├── static/  静态文件
  │   └── main/
  │        ├── __init__.py  创建蓝本
  │        ├── errors.py  定义的错误路由
  │        ├── forms.py  表单对象
  │        └── views.py  程序路由
  │    ├── __init__.py  app的构造文件
  │    └── models.py  数据库模型
  ├── migrations/  数据库迁移脚本
  ├── venv/  虚拟环境
  ├── requirements.txt  所有依赖包及其版本号
  ├── config.py  配置文件
  └── manage.py  启动程序及其他程序
```

## config
```
class Config:
    SECRET_KEY = os.environ.get('SECRET_KEY') or 'hard to guess string'
    SQLALCHEMY_COMMIT_ON_TEARDOWN = True

class DevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = os.environ.get('DEV_DATABASE_URL') or \
    'sqlite:///' + os.path.join(basedir, 'data-dev.sqlite')

class ProductionConfig(Config):
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or \
    'sqlite:///' + os.path.join(basedir, 'data.sqlite')
```

## Database
简单写了点，大家可以一起添加

```
class User(db.Model):
'''用户表'''
    __tablename__ = 'users'
    id = 
    username = 
    password_hash = 


class Origin(db.Model):
'''原始数据表'''
    __tablename__ = 'origin'
    id
    待添加


class Magic(db.Model):
'''神奇公式数据表'''
    __tablename__ = 'magic'
    待添加
```


## Web
```
class RegisterForm(FlaskForm):
    '''用户注册表单'''



class LoginForm(FlaskForm):
  '''用户登陆表单'''

```
