api快捷查找表
# login
## /User/login
用途|请求方式|必填|返回|备注
 -|-|-|-|-
 登录|get|UserLogin|false/ok/failed|接受数据为id、password、Type
# admin
## /admin/findByAdminid/{id}
  用途|请求方式|必填|返回|备注
 -|-|-|-|-
 查找一个管理员信息|get|id|一个admin信息|

## /admin/findAllAdmin
用途|请求方式|必填|返回|备注
-|-|-|-|-
显示所有管理员信息|get| |所有admin信息|自动分页、按id升序排列

## /admin/findByName/{name}
用途|请求方式|必填|返回|备注
-|-|-|-|-
根据管理员姓名模糊查询|get|name| | 

#student

## /student/findById/{id}
用途|请求方式|必填|返回|备注
-|-|-|-|-
查找一个学生信息|get|id|一个student信息|

## /student/findByName/{name}
用途|请求方式|必填|返回|备注
-|-|-|-|-
模糊查找一个学生姓名|get|name||

## /student/findAllStudent
用途|请求方式|必填|返回|备注
-|-|-|-|-
查找所有学生信息|get| |所有学生信息|自动分页、按id升序排列

#teacher
## /teacher/findById/{id}
用途|请求方式|必填|返回|备注
-|-|-|-|-
根据id查找一个教师信息|get|id|一个teacher信息|

## /teacher/findAllTeacher
用途|请求方式|必填|返回|备注
-|-|-|-|-
查找一个所有教师信息|get||所有teacher信息|自动分页、按id升序排列

## /teacher/findByName

