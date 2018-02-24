### 什么是流程实例、执行对象、任务？
1. 流程实例(ProcessInstance):流程按照流程定义执行一次过程，就是流程实例。
2. 执行对象(Execution):
3. 任务(Task)：当前节点类型是Task。

### 个人任务及其三种分配方式
1. 在jpdl.xml中直接写assignee = "zhangsan".
2. 在jpdl.xml中写assignee="#{userId}",变量的值是String,然后使用流程变量指定办理人.
3. 使用AssignmentHandler接口,在类中定义assignable.setAssignee(userId);//指定任务办理人.
(注:使用任务ID和办理人重新指定办理人 processEngine.getTaskService().assignTask(taskId,userId);

### 组任务
