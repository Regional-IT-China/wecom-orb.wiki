The Wecom Orb is an "application" that executes as a part of your job on CircleCI. In order to receive notifications, we must authenticate our application.


# 1. Create a Wecom Group Robot
- As a wecom chat group owner, add a group robot
![image](https://github.com/Regional-IT-China/wecom-orb/assets/9637665/80142642-a7c9-4d07-9a38-c92158d63a51)
![image](https://github.com/Regional-IT-China/wecom-orb/assets/9637665/92137717-05a5-4d20-9868-e30f600c814c)
![image](https://github.com/Regional-IT-China/wecom-orb/assets/9637665/ee223461-1701-48ed-8f6c-6208adc90930)

- Copy the key from the webhook url. 
Eg: If Webhook url is `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=709868f1-d96d-43b3-a806-4ec6f0d9cf2e`, the copy the key `709868f1-d96d-43b3-a806-4ec6f0d9cf2e`

# 2. Create a CircleCI Context
A context is a storage container for a bucket of environment variables. We can attach multiple contexts to a job and restrict access to certain contexts if needed.

See: [Using Contexts](https://circleci.com/docs/2.0/contexts/)

![image](https://github.com/Regional-IT-China/wecom-orb/assets/9637665/aca60f2f-d3b2-4c03-8f00-933f98f97908)

We recommend you create a CircleCI context for each Wecom group robot and store the key as WECOM_ACCESS_TOKEN environment variable.


