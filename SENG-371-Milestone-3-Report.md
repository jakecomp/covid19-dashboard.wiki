# Introduction # 
The covid19-dashboard repo is interactive web based dashboard which displays analytics on COVID-19. This dashboard makes use of Django,Plotly and JavaScript. The group decided to switch repos as this website was something that could run/test faster with our bug fixes and feature implementations. The original repo can be found here: https://github.com/BrianRuizy/covid19-dashboard  

![image](https://user-images.githubusercontent.com/44540913/163516815-a36fc229-411f-49f5-b3ff-a2fd9f3f8831.png)
# Bug Fixes and Feature Implementations #  

## Issue #2 Make Cases's Table Downloadable ##  

Assignee: Josh Berryman

Upon reviewing the issues found in the original repo, we came upon a request to make our cases table downloadable. The overall idea was to be able a button located on the dashboard which allowed users to download the most recent global dataset for COVID-19.  

![image](https://user-images.githubusercontent.com/44540913/163516408-23e28adf-303b-45d7-8e50-2789d5d0d1f0.png)  

The original plan for the feature request was to create a function which would send a request to our backend services for the most recent COVID-19 data. During the process of implementation Josh noticed that the data is simply accessible via our HTML table element. Josh then implemented an additional JS function within a file called download.js which extracts the data from our HTML table and formatted the data in such a way that it could be downloaded as a csv file.  

### Testing of Issue #2 ### 
Josh researched how one could automate a test which would verify that when someone clicks the download button that they get a csv file which contains all the relevant data. Unfortunately Josh couldn't find a direct way of doing this so we had to rely on manual testing. This is something if we had more time we would have liked to improve on since manual testing should me kept to a minimum and we would like to automate most of our tests. The image below shows the csv file that is downloaded onto a users computer when they click the download button to verify that we performed an manual test. 

![image](https://user-images.githubusercontent.com/44540913/163692799-3c0252dc-7a49-41c0-89a2-ff3369422f1c.png) 

## Issue #4 Containerization ##  
Assignee: Edra (with some help from Jakob) 
 
![image](https://user-images.githubusercontent.com/44540913/163518325-2ddd43d4-7cd9-4d19-849b-b274f3d8053f.png)  

Containerization was not on the original repo's issue board however we decided to implement docker containerization as a result of a bug we experienced while attempting to first run the web-based dashboard. Edra who has Python 3.10 on his local (macOS) machine noticed he couldn't properly start up the web service due to some dependencies on older Python versions, namely Python 3.8. Jakob and Josh did not run into such issues as they ran the web service on a Linux environment who's default Python version was 3.8. A screen shot of the error messages Edra received while attempting to run the dashboard is shown below. 

![image](https://user-images.githubusercontent.com/44540913/163692936-674cb14d-2621-4c59-a9b3-c8f56cdecd6d.png) 

The team decided that this application needed to be containerized in order to solve the issues Edra was experiencing and we believed it would be appropriate to make this a bug fix/feature implementation in our milestone 3 project since we learned about containerization in class and this would be great opportunity to put on knowledge into practice.  

Our planned implementation was to create a Dockerfile which drew from a base image of Python 3.8 so we can easily install all the dependencies our application has into the container. The final result of our Dockerfile can be seen by the image below: 

![image](https://user-images.githubusercontent.com/44540913/163693046-d27097ea-b828-4e54-a0f1-c850b1f8fdaf.png) 

### Testing of Issue #4 ### 
The team ran into a similar situation of not knowing how to automate the testing for our bug fix/feature implementation. Since for this issue we are creating a Dockerfile that could run the dashboard we weren't entirely sure of how to implement this as an automated test. Sadly, we had to revert to manual testing in order to verify that our new feature worked properly. The successful result of the docker build can be seen below which verifies our implementation ran correctly. 

 ![image](https://user-images.githubusercontent.com/44540913/163693150-b6f063f0-89b4-4db5-b9e3-276a71b62c3a.png) 

## Issue #1 Recovered Data Not Population ##  
Assignee: Jakob 

At the start of this milestone report one may have noticed that the "Recovered" metric reads 0 and the logarithmic graph appears to have one metric that has dropped to 0.  
![image](https://user-images.githubusercontent.com/44540913/163731850-b638305b-eeac-4597-8912-86968d2177b5.png) 

![image](https://user-images.githubusercontent.com/44540913/163731860-a64f8f20-364e-4e0d-8597-c8578e37ab02.png) 

The goal for this bug fix was to discover why the recovered data was no longer being populated on the front-end UI. Upon further investigation Jakob discovered that the recovery data source that the back-end was pulling was no longer being supported. The data source for the recovery data comes from John Hopkins University (JHU) which can be found here: 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_recovered_global.csv' 

In the repo JHU explains that due to a lack of sophisticated reporting the "Recovered" data metric was no longer being supported.The team then had to come together and discuss how to move forward with the recovered data no longer available. Jakob first suggested that perhaps one could calculated the recovered metric by simply subtracting the number of deaths from the number of confirmed cases. After some time however, Jakob and the rest of the team agreed this was a crude way to calculate such a metric. After further team discussions and looking at other issues on the original repo's issue tracker, it was decided that we would replace the "Recovered" metric with vaccination metrics. 

In order to create a vaccine metric we first needed to ensure that we could get accurate, and reliable vaccine data that was being updated frequently. Luckily, Jakob found a data source provided by Our World In Data who's repo with all the vaccine data can be seen here: https://github.com/owid/covid-19-data 

The data source Jakob found was verified by the rest of the team members that the data was in fact accurate and reliable. Jakob then went into the back-end and implemented the change in both python and JavaScript. The main changes Jakob had to make was first reading in the vaccine data set, and joining it with the other data that was being pulled in such as confirmed cases and deaths. Jakob implemented the vaccine metrics in 2 main ways:  

1. Fetch the total number of people fully vaccinated to replace the "Recovered" metric on the main header 
2. Populate the logarithmic plot with number of people becoming fully vaccinated per day 

The final results of replacing the recovered metrics with vaccine metrics can be seen by the images below:  

![image](https://user-images.githubusercontent.com/44540913/163732873-d20c47c7-579c-4ca5-827c-9e9946a361d7.png)
 
![image](https://user-images.githubusercontent.com/44540913/163732888-c6311277-988d-4b40-a671-e7a8d4448dad.png) 

### Testing of Issue #1 ### 
Jakob created 4 tests within tests.py file under the processdata directory. These cover the following test cases: 

1. Test if the vaccine data source still exists 
2. Test that proper data cleaning is done while performing vaccine metric calculations 
3. Test that the calculated number of fully vaccinated people does not exceed the earths population and is greater than 0 
4. Test that our vaccine data has been updated within the past week 

Test #3 is shown by the image below to provide an example 
![image](https://user-images.githubusercontent.com/44540913/163733117-1066db43-5f39-4409-8d2c-fe345e25443f.png)

The overall purpose of these tests where to ensure that the way we are constructing vaccine our metrics is correct and that we have data to properly create these metrics. Test 1 and 2 particularly are designed to catch a when our vaccine data is no longer being provided (as what happened to the original recovery metrics). 

A screenshot of the successful run of all 4 tests is shown below (please note it shows 6 tests as one test case used multiple asserts):
![image](https://user-images.githubusercontent.com/44540913/163733302-d1fbb6b0-508a-4649-91e1-537254a0e539.png) 

## Issue #3 Replace Bubble Map with Heat Map ##  
Intended Assignee: Edra

Originally the team wanted to fix a bug where the bubbles present on the world map made it difficult to actually see the map. The plan was to replace the bubble map with a heat map. This issue was placed on the back burner however once Edra began experiencing difficulty running the application on his machine. The team seemed it fit that Edra work on creating a Dockerfile in order to containerize the application and only come back to this issue if Edra had time to do so. 

Given the time constraints of this assignment, and external forces such as final exams, the team and Edra where not able to finish this issue however we wanted to make note of it in this milestone report. 

# Conclusion # 
In conclusion the team made 3 bug fixes/feature implementations 

1. Josh made a button that when clicked downloaded the most recent global COVID-19 data as a csv file 
2. Edra created a Dockerfile which containerized the entire application making it much easier to run
3. Jakob replaced the unsupported recovery metrics with vaccine metrics 

The team had a great time working on this milestone, and while we faced many unexpected challenges we are happy with the net outcome.

# Work Log #  

The team work log for this milestone is shown below. Overall everyone contributed their fair share of work and no team work issues occurred while working on this milestone.  

![image](https://user-images.githubusercontent.com/44540913/163518380-86ea3593-29c5-454a-a8ae-6daf449e3403.png)