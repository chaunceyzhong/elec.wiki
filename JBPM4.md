### 1. 什么是流程实例、执行对象、任务？
1. 流程实例(ProcessInstance):流程按照流程定义执行一次过程，就是流程实例。
2. 执行对象(Execution):
3. 任务(Task)：当前节点类型是Task。

***

### 2. JBPM4重要表
1. SELECT * FROM jbpm4_participation #组任务
2. SELECT * FROM jbpm4_id_group #工作流的角色表
3. SELECT * FROM jbpm4_id_user #工作流的用户表
4. SELECT * FROM jbpm4_id_membership #角色用户关联表
#### 部署对象和流程定义
5. SELECT * FROM jbpm4_deployment  #部署对象表
6. SELECT * FROM jbpm4_deployprop  #流程定义表
7. SELECT * FROM jbpm4_lob #资源文件表，使用blob字段存放文件
8. SSELECT * FROM jbpm4_property#指定下一个主键ID
#### 执行对象和流程实例
9. SELECT * FROM jbpm4_execution  #正在执行的执行对象表
10. SELECT * FROM jbpm4_hist_procinst #流程实例的历史表
11. SELECT * FROM jbpm4_task  #正在执行的任务表（只有任务活动，表中才存在数据）
12. SELECT * FROM jbpm4_hist_task  #任务的历史表（只有任务活动，表中才存在数据）
13. SELECT * FROM jbpm4_hist_actinst #所有活动的历史表（包括任务和非任务）
14. SELECT * FROM jbpm4_variable #流程变量 


***


### 3. 个人任务及其三种分配方式
1. 在jpdl.xml中直接写assignee = "zhangsan".
2. 在jpdl.xml中写assignee="#{userId}",变量的值是String,然后使用流程变量指定办理人.
3. 使用AssignmentHandler接口,在类中定义assignable.setAssignee(userId);//指定任务办理人.
(注:使用任务ID和办理人重新指定办理人 processEngine.getTaskService().assignTask(taskId,userId);

### 4. 组任务
#### 组用户（ jbpm4_participation）及三种分配方式：
1. 在.jpdl.xml中直接写 candidate-users=“小A,小B,小C,小D"
2. 在.jpdl.xml中写 candidate-users =“#{userIds}”，变量的值要是String的。
   使用流程变量指定办理人
              Map<String, Object> variables = new HashMap<String, Object>();
              variables.put("userIDs", "大大,小小,中中");
3. 使用AssignmentHandler接口，使用类实现该接口，在类中定义：
    1. assignable.addCandidateUser("张无忌");
    2. assignable.addCandidateUser(“张三丰”);   
    3. processEngine.getTaskService().takeTask(taskId, userId);组任务分配给个人任务
    4. processEngine.getTaskService().assignTask(taskId, null);个人任务分配给组任务：
    5. processEngine.getTaskService().addTaskParticipatingUser(taskId, userId, Participation.CANDIDATE);向组任务添加人
    6. processEngine.getTaskService().removeTaskParticipatingUser(taskId, userId, Participation.CANDIDATE); 向组任务删除人
#### 负责组（candidate-groups ）
1. /**设置工作流的角色和用户(建议使用自己项目的，不用工作流)*/
		```
                IdentityService identityService = processEngine.getIdentityService();
		//创建3个用户
		identityService.createUser("张三", "三", "张");
		identityService.createUser("李四", "四", "李");
		identityService.createUser("王五", "五", "王");
		//创建2个角色`
		identityService.createGroup("部门经理");
		identityService.createGroup("总经理");
		//创建用户和角色的关联`
		identityService.createMembership("张三", "部门经理");
		identityService.createMembership("李四", "部门经理");
		identityService.createMembership("王五", "总经理");
                ```


    

