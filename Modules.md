## xAPI
xAPI is the protocol our Rise modules use to send data back and forth to our server. This includes data for mastery questions, quiz answers, progress in the module and autograding info. This is used with LRS (Learning Record Store) - we build our own mock LRS that has the bare minimum functionality to just work with our modules and our grading (info for this can be found in `/lib/lrs_xapi_mock` and `/app/controllers/lrs_xapi_mock_controller`). If Rise360 ever updates module stuff we might need to change some of what we have set up, but we hopefully won't need to touch this. 

Rise360Modules are not submitted, instead the rise360_zipfile automatically emits xAPI events for user interactions with the content that are recorded in Rise360ModuleInteractions, which is then used to automatically grade students for participation/engagement.

There are a lot of comments in `lib/lrs_xapi_mock.rb` that explain the data that comes back from Rise and the format it comes back in so for more information make sure to read all of the comments in that file. 

For additional information on xApi and Rise360:
 - https://articulate.com/support/article/Implementing-Tin-Can-API-to-Support-Articulate-Content#launching-public-content
 - https://xapi.com/try-developer/
 - https://learningpool.com/how-to-launch-elearning-content-using-xapi/

## Rise360 Modules
To view course modules in Articulate Rise360 sign in using the admin.rise@bebraven.org OKTA card and then go to [rise.articulate.com/folder/all](https://rise.articulate.com/folder/all). To export modules to upload to Canvas, click into the module you want to use, click "Export" and make sure the 'Export Type' is set to 'LMS' and the 'LMS' dropdown is set to 'xAPI'. For 'Tracking' the first one should be selected ('Track using course completion' set to 100%). Once you export, it should be in your downloads and you can add it to one of your test courses by going to https://platformweb/rise360_modules and clicking 'Add Module'. If you are just using it in your test environment you can name it whatever you'd like, choose the downloaded file and click 'Save', it takes a minute or two to save so just hang tight. 

## Reading Returned Data from Rise360 Modules
If you want to look at Rise360 Module data for a specific student (maybe because their grade was not what they expected), start by masquerading as that student in Canvas (by going to the Canvas course they are enrolled in, going to the people tab, finding the user and masquerading as them). Then in the "grades" tab, find the module they submitted and click into it to view the submission details so you can see what time they submitted the module at. At the top of the module it will always say them submitted, Jan 1, 1970, but if you look in the "On Time" section it will show when they actually submitted the module (the only time you won't see this here is when someone did not actually submit the module and it got autosubmitted for them - this can happen if they don't scroll all the way to the bottom of the module since it only submits after you complete 100% of the module by scrolling to the bottom. If a Fellow submits late you should still be able to see their submitted at time). In the module submission below, you can see the Fellow submitted at Nov 1, at 11pm. 

<img width="702" alt="Screen Shot 2022-12-16 at 10 53 40 AM" src="https://user-images.githubusercontent.com/30561514/208147746-18f73120-b5ed-4a61-98ea-f8037a222b49.png">

If you want to see the data that goes along with their module submission, go to [Honeycomb](https://ui.honeycomb.io/braven/datasets/platform.braven.org), make sure you have the production dataset selected (from the dropdown in the top left corner, choose "platform.braven.org"). Then in the top right corner, from the dropdown showing the time window, usually automatically set to "Last 2 hours", you can select custom and change the start and end time. For the module that was submitted at 11pm, I selected a time frame between Nov 1 at 10:50pm to Nov 1 at 11:05 pm (sometimes I'll make the window a little bigger if nothing comes back. Then in the WHERE box, I added two different queries, the first was to search for the user who submitted the module. I looked up the Canvas user's name in the [Platform Admin Dashbaord users page](https://platform.braven.org/users) and grabbed the user ID out of the url after clicking into the correct user page and making sure the Canvas ID matched their Canvas user ID (https://platform.braven.org/users/4038). After seeing the user ID was 4038, in the WHERE box I added the query `app.user.id = 4038`. The second WHERE query I added was where `app.xapi.unpacked_json exists` since this is the module data we want. After clicking, 'Run Query', from the left hand side under 'fields' I checked off `app.xapi.unpacked_json` so I could see the data returned for this user as they completed the module. See the image below for the settings mentioned here. 
<img width="1169" alt="Screen Shot 2022-12-16 at 12 01 22 PM" src="https://user-images.githubusercontent.com/30561514/208152815-9a99a069-157e-4362-a6a4-350ae335146e.png">


Rise360 sends and receives payloads to the /activities/state xAPI endpoint. In the payload, the object that has an `a` key in it represents the mastery quiz. The resulting object should look something like this:
```
 {
  progress: {
  lessons: {
   0: {c: 1, p: 100, i: {...}},  // Not a quiz
   1: {c: 1, p: 100, i: {...}},  // Not a quiz
   2: {a: 4, c: 1, ps: 80, p: 100, s: 33, ...},  // Quiz!
  }
 }
```
The `c` key should always = 1 once you've finished the quiz (c: completed), when it's nil, the module thinks you haven't completed the quiz and doesn't let you continue to the next section. The `rr` should always = true once you've finished the quiz (no idea what it stands for), but when it's nil, the module shows a broken screen instead of the nice results animation. 

Below is an analysis of how to read the quiz data (the object in the returned `app.xapi.unpacked_json` that contains an `a` key).

After opening the quiz for the first time, the quiz object looked like this: 
```
{"a":1,"ps":"","qd":true,"ql":[],"i":{}}
```

After getting first question right, which was a checkbox question where I selected checkboxes 2, 3, 5, 6 - the data looked like this (you can see it shows I checked 1, 2, 4, 5 because the starting index for checkboxes is 0. The `p` key on the first line below stands for something along the lines of points possible and the `s` key shows how many points I have, so at this point I have 20/20. The image beneath shows my checkbox selection to the first question. 
```
{"a":1,"ps":"","p":20,"s":20,"qd":true,"ql":[],"i":{
  "0":{"c":1,"k":1,"x":[1,2,4,5]}
  }
}
```
<img width="742" alt="Screen Shot 2022-12-15 at 6 59 13 PM" src="https://user-images.githubusercontent.com/30561514/208132048-676a81b0-1028-41d2-a77e-27006fb584f9.png">

After getting second question wrong, which was another checkbox question where I selected the first three checkboxes, the object with the `a` key looked like the object below. The image beneath is the actual question. You can see the `p` is now 40 and the `s` is 20, so I have a 20/40 point score.
```
{"a":2,"ps":"","p":40,"s":20,"qd":true,"ql":[],"i":{
  "0":{"c":1,"k":1,"x":[1,2,4,5]},
  "1":{"c":1,"k":0,"x":[0,1,2]}
  }
}
```
<img width="597" alt="Screen Shot 2022-12-15 at 7 05 51 PM" src="https://user-images.githubusercontent.com/30561514/208132117-6f3b9fe9-6843-4f1c-b060-79d936634cd6.png">

After getting third question correct, which was a single select question (I selected the second option, so the `s` key is 1 because that represents which item you selected and the index of answers starts at zero), I had a 40/60 points and the mastery data object looked like this (question image pasted beneath):
```
{"a":3,"ps":"","p":60,"s":40,"qd":true,"ql":[],"i":{
  "0":{"c":1,"k":1,"x":[1,2,4,5]},
  "1":{"c":1,"k":0,"x":[0,1,2]},
  "2":{"c":1,"k":1,"s":1}
  }
}
```
<img width="589" alt="Screen Shot 2022-12-15 at 7 08 54 PM" src="https://user-images.githubusercontent.com/30561514/208132194-137689ba-7c8f-4d4a-9062-e241b2e934d8.png">

After getting fourth question wrong, which was another single select question (I selected the second option), I had a 40/80 points and the mastery quiz data object looked like this:
```
{"a":4,"ps":"","p":80,"s":40,"qd":true,"ql":[],"i":{
  "0":{"c":1,"k":1,"x":[1,2,4,5]},
  "1":{"c":1,"k":0,"x":[0,1,2]},
  "2":{"c":1,"k":1,"s":1},
  "3":{"c":1,"k":0,"s":1}
  }
}
```
<img width="561" alt="Screen Shot 2022-12-15 at 7 10 12 PM" src="https://user-images.githubusercontent.com/30561514/208132359-193f4813-0bd6-404d-af96-485aecbb7803.png">

After getting fifth question of checkboxes correct, I selected checkboxes 1, 4, 5, 6, the response object looked like this and I had 60/100 points. 

```
{"a":5,"c":1,"ps":"","p":100,"s":60,"qd":true,"ql":[],"rr":true,"pq":true,"i":{
  "0":{"c":1,"k":1,"x":[1,2,4,5]},
  "1":{"c":1,"k":0,"x":[0,1,2]},
  "2":{"c":1,"k":1,"s":1},
  "3":{"c":1,"k":0,"s":1},
  "4":{"c":1,"k":1,"x":[5,4,0,3]}
  }
}
```
<img width="725" alt="Screen Shot 2022-12-15 at 7 19 17 PM" src="https://user-images.githubusercontent.com/30561514/208132396-28eeb1fd-ef15-483e-a394-da206b9dfa8d.png">

After finishing quiz and clicking to continue, the data object looked like below, with the `a` key set to 6, a should show one more than the number of questions after the quiz (I don't know why).
```
{"a":6,"c":1,"ps":"","p":100,"s":60,"qd":true,"ql":[],"rr":true,"pq":true,"i":{...
```

## The keys I know stand for: 
Outside the questions:
* `a` - how many questions (at the end plus 1)
* `p` - how many points possible
* `s` - how many points I have

Inside the questions:
* `k` - whether they got the question correct or not, 1 for correct, 0 for incorrect
* `x` - shown on checkbox/multi select questions, shows which answer numbers you selected, starting with index of 0
* `s` - shown on single select questions, shows which option you selected, starting with an index of 0 