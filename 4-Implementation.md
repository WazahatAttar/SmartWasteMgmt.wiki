# This project’s implementation is divided into three-phase:

## 1. Client-side:
### - registering your device with AWS 

1. Log-In to the AWS console and under the services pane search for ‘AWS IoT Core’.

2. Navigate to Manage > thing and in that choose ‘Register a thing’.

3. After that choose ‘Create a single thing’

4. Enter the Name that you want and just click next.
![](https://miro.medium.com/max/1400/1*cmSdwPp4_LFiOpB1H6NlUw.png)

5. Choose on ‘Create Certificate’.

6. Download all the certificates that are generated and store all in one folder. And for the Root CA certificate download ‘RSA 2048 bit key’ from this link.
![](https://miro.medium.com/max/1400/1*ITSEIukWaeCGMi1oZ6291g.png)

7. Once downloaded all the certificates then click on ‘Activate’ and then click ‘Done’.

8. Thus, you will be able to see your newly created thing under the ‘Things’ section on the AWS console.
![](https://miro.medium.com/max/1400/1*m97O7CSqs52DF21qBxNX_A.png)

9. Now redirect to ‘Secure > Policies’.

10. Create the Policy.


11. redirect to ‘Secure > Certificates’, click on three dots that are showing on the right side of the certificates and click ‘Attach a policy’.
![](https://miro.medium.com/max/1400/1*COO3QY9eQb4MhFs9mKP-2A.png)

12. Check the check-box of the policy that you recently created and click ‘Attach’.


### - programming the NodeMCU ESP8266 so that it will send data to AWS IoT Core Console

    - In your Arduino sketchbook directory, create tools the directory if it doesn't exist yet. You can find the location of your sketchbook directory in the Arduino IDE at ‘File > Preferences > Sketchbook’ location.
    - Unpack the tool into tools directory (the path will look like <sketchbook directory>/tools/ESP8266FS/tool/esp8266fs.jar).
    - Restart Arduino IDE.
    - Now copy the code from the Github link and paste in you Arduino IDE and then make sure to update your Wifi SSID, Password, and AWS Endpoint.
    - Then connect your NodeMCU ESP8266 with your PC and then choose the ‘NodeMCU 1.0’ and choose the correct ‘Port’.
    - Once that is completed click on ESP8266 Sketch Data Upload and on completion of that upload it on the NodeMCU ESP8266.
    - You will be able to see the output on your Arduino’s Serial Monitor.
![](https://miro.medium.com/max/1400/1*k2LcgcMnG8NgmcQJbe0Avw.png)
    - Now navigate to ‘AWS IoT Core’ console, click on ‘Test’. You’ll be to see the below-shown page:
    - Now in the ‘Subscription topic’ enter the topic that you’ve written in your code


## 2. AWS configuration:
### - fetching data from AWS IoT Core console into the DynamoDB database and storing it 
    Open AWS Management Console and navigate to the ‘AWS IoT Core’ page under the Services.

    Under the ‘Act’ section you’ll find ‘Rules’, navigate to the ‘Rules’ page.

    Choose on ‘create a rule’ and in the Name and Description text box enter the name that you want.
![](https://miro.medium.com/max/1400/1*YP-BcsqU1lh7RYH52v6LQw.png)

    In the ‘Rule query statement’ enter the below-given code:
    (Note: Here ‘outTopic’ is the topic that you are subscribed with)

    SELECT *, timestamp() AS ts FROM 'outTopic'

    In ‘Set, one or more actions’ choose ‘Add Actions’.

    Select ‘Split message into multiple columns of a DynamoDB table (DynamoDBv2)’ and then click on ‘configure action’.

    After that select ‘Create new resource’, you’ll be redirected to the dynamoDB console.

    Create a new table and name it as per your wish.
    i. Primary key — mac_Id (String).
    ii. Click on ‘Add sort key’.
    iii.Sort key — ts (Number).

    Scroll down and uncheck ‘default settings’ and under the ‘Auto Scale’ uncheck ‘Read Capacity’ and ‘Write Capacity’ and change both the values to ‘1’.

    Scroll down and click on ‘Create’. This will take a few seconds to create and your dashboard will look like:
![](https://miro.medium.com/max/1400/1*utOxejtSky9Q1QG-wMFt2w.png)

    Again Go back to the AWS IoT console and click on the ‘refresh’ button next to ‘create new resource’. After refreshing, you will be able to see the table that you have recently created, choose that table.

    Under the ‘Choose or create a role to grant AWS IoT access to perform this action.’ in that choose ‘create a new role’.

    Enter the name as per your wish and click on ‘Create role’.

    Click on ‘Add Action’. Your dashboard will look like:

    Scroll down to the bottom of the page and click on ‘Create rule’.
![](https://miro.medium.com/max/1400/1*QGypPlrk0Mk756bVTY4bRw.png)

    Now just plug your NodeMCU into your PC and in your AWS IoT core console navigate to the ‘Test’ section, subscribe to the topic that you defined in your code in my case it’s ‘outTopic’.
    The output screen will look like:

    Redirect to the DynamoDB console and select the table in which data will be stored.
    Choose ‘Items’ and here you will find all your sensor data.
![](https://miro.medium.com/max/1400/1*duvT1x-q9rLWHZjgrMElEQ.png)

In the AWS management console, navigate to AWS IAM.

    Navigate to the ‘Roles’ pane and click on Create role.
![](https://miro.medium.com/max/1400/1*85xuDcCnXONUPF9MzcotCw.png)

    Choose ‘Lambda’ and then click on ‘Next: Permissions’. 

    In the search box search for ‘dynamoDB’ and check the checkbox of “DynamoDB full access” then click on Next: Tags.
![](https://miro.medium.com/max/1400/1*CxuOav0Q3Szb7QJK3pcr2A.png)
    On the final screen give the role-name as per your wish and then click on create the role. On the role page, you will be able to see the role that you have created.

### - creating an API key 
    Open AWS Management Console and navigate to the ‘AWS API GATEWAY’ page.

    Scroll down and choose REST API without a Private tag as our API key will be triggered from HTML Page and it may not be within VPC.
![](https://miro.medium.com/max/1400/1*u_kwsaMxYMl0Ac8rq_If_Q.png)

    After clicking on Build, choose ‘new API’, give name and description as per your wish, and finally click on ‘Create’.

    Navigate to ‘Actions > Create Resource’. Enter Resource Name: GET.
    Make sure that you check the checkbox of ‘Enable API Gateway CORS’ and then click on Create Resource.
    ![](https://miro.medium.com/max/1400/1*VBoMLhXAz3OoqLL6zsTODg.png)
    
    Again click on ‘Actions > Create method’ and in that choose GET. A configuration page will be opened in that choose Lambda Function and in the lambda function write the name of the function that you have defined and then click on Save.
![](https://miro.medium.com/max/1400/1*MvdZiJeRWksBIMfL8WvehQ.png)

    After clicking OK your dashboard will show one diagram about how the process flows.

    Now again click on Deploy API from the Actions drop-down menu.
![](https://miro.medium.com/max/1400/1*9BYA3bQlEdgGd5YsQqBGMQ.png)

    Enter the below-given information:
    Deployment stage: [New Stage]
    Stage name: v1
    Stage description: v1
    After configuring this step click on Deploy.

    Expand the v1, you will be able to see the GET method and on clicking it you will find one link, save that link.

    Copy the API URL and paste in the browser you will see the demo page as output.
    You can configure as per your own needs.
![](https://miro.medium.com/max/1400/1*CkLV2H9vSGyWKKIQlR663Q.png)

    


### - configuring the Lambda function.
    Open AWS Lambda console.
    Click on the Create function and enter the below-given information:
    Function Name: demo
    Runtime: Python 3.8
    Under the change default execution role choose ‘Use an existing role’ and in that select the role that you have created earlier.
    And finally, click on ‘Create’.


###

## 3. FrontEnd-side:
### - creating a webapp
We have used HTML and JavaScript to create a simple app, that displays the distance in real time
### - fetch latest data from the gateway.
Simplified HTTP Client Request is used to call the API

# WebApp Link: https://shahdharmil.github.io/