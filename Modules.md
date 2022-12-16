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
If I want to look at Rise360 Module data for a specific student (maybe because their grade was not what they expected), I would start by masquerading as that student in Canvas (by going to the Canvas course they are enrolled in, going to the people tab, finding the user and masquerading as them). Then in the "grades" tab, I would find the module they submitted and click into it to view the submission details so I could see what time they submitted the module at. At the top of the module it will always say them submitted, Jan 1, 1970, but if you look in the "On Time" section it will show when they actually submitted the module (the only time you won't see this here is when someone did not actually submit the module and it got autosubmitted for them - this can happen if they don't scroll all the way to the bottom of the module since it only submits after you complete 100% of the module by scrolling to the bottom. If a Fellow submits late you should still be able to see their submitted at time). 

Rise360 sends and receives payloads to the /activities/state xAPI endpoint that are things like the following, both JSON and just plain content, but for both it expects the Content-Type to be 'application/octet-stream' (or perhaps something equivalent, but this is what the browser shows).
   stateId=cumulative_time:    123456 or NaN
   stateId=bookmark:           #/lessons/xQvXXBKjohmGHnPUlyck9VqMlQ0hgcgy
   stateId=suspend_data:       {"v":1,"d":[123,34]]}

The resulting object should look something like this:
 {
  progress: {
  lessons: {
   0: {c: 1, p: 100, i: {...}},  // Not a quiz
   1: {c: 1, p: 100, i: {...}},  // Not a quiz
   2: {a: 4, c: 1, ps: 80, p: 100, s: 33, ...},  // Quiz!
  }
 }

IFF the lesson value has an `a` key, it's a mastery quiz.
     
(`c`, `rr`, and `pq`).
`c` should always = 1 once you've finished the quiz (c: completed); when it's nil, the module thinks you haven't completed the quiz and doesn't let you continue to the next section. `rr` should always = true once you've finished the quiz (no idea what it stands for); when it's nil, the module shows a broken screen instead of the nice results animation. 


- Quiz opened
{"a":1,"ps":"","qd":true,"ql":[],"i":{}}}

- After getting first questions right, of checkboxes I selected checkboxes 2, 3, 5, 6 and they were all write
{"a":1,"ps":"","p":20,"s":20,"qd":true,"ql":[],"i":{"0":{"c":1,"k":1,"x":[1,2,4,5]}}}} 
<img width="742" alt="Screen Shot 2022-12-15 at 6 59 13 PM" src="https://user-images.githubusercontent.com/30561514/208132048-676a81b0-1028-41d2-a77e-27006fb584f9.png">

- After getting second question wrong, of checkboxes, it shows I selected the first three checkboxes - had to pick three 0 and 2 were correct selections, but 1 was not even though I picked it)
{"a":2,"ps":"","p":40,"s":20,"qd":true,"ql":[],"i":{"0":{"c":1,"k":1,"x":[1,2,4,5]},"1":{"c":1,"k":0,"x":[0,1,2]}}}}
<img width="597" alt="Screen Shot 2022-12-15 at 7 05 51 PM" src="https://user-images.githubusercontent.com/30561514/208132117-6f3b9fe9-6843-4f1c-b060-79d936634cd6.png">

- After getting third question of select one option right - selected the second option
{"a":3,"ps":"","p":60,"s":40,"qd":true,"ql":[],"i":{"0":{"c":1,"k":1,"x":[1,2,4,5]},"1":{"c":1,"k":0,"x":[0,1,2]},"2":{"c":1,"k":1,"s":1}}}}
<img width="589" alt="Screen Shot 2022-12-15 at 7 08 54 PM" src="https://user-images.githubusercontent.com/30561514/208132194-137689ba-7c8f-4d4a-9062-e241b2e934d8.png">

- After getting fourth question of select one option wrong - selected the second option
{"a":4,"ps":"","p":80,"s":40,"qd":true,"ql":[],"i":{"0":{"c":1,"k":1,"x":[1,2,4,5]},"1":{"c":1,"k":0,"x":[0,1,2]},"2":{"c":1,"k":1,"s":1},"3":{"c":1,"k":0,"s":1}}}}
<img width="561" alt="Screen Shot 2022-12-15 at 7 10 12 PM" src="https://user-images.githubusercontent.com/30561514/208132359-193f4813-0bd6-404d-af96-485aecbb7803.png">

- After getting fifth question of checkboxes correct, selected checkboxes 1, 4, 5, 6
{"a":5,"c":1,"ps":"","p":100,"s":60,"qd":true,"ql":[],"rr":true,"pq":true,"i":{"0":{"c":1,"k":1,"x":[1,2,4,5]},"1":{"c":1,"k":0,"x":[0,1,2]},"2":{"c":1,"k":1,"s":1},"3":{"c":1,"k":0,"s":1},"4":{"c":1,"k":1,"x":[5,4,0,3]}}}}
<img width="725" alt="Screen Shot 2022-12-15 at 7 19 17 PM" src="https://user-images.githubusercontent.com/30561514/208132396-28eeb1fd-ef15-483e-a394-da206b9dfa8d.png">


- Scored 60% (p: 100, s: 60)
<img width="582" alt="Screen Shot 2022-12-15 at 7 22 35 PM" src="https://user-images.githubusercontent.com/30561514/208132419-44f30981-b532-4b7e-890a-8c9fc9768c3f.png">

- After finishing quiz (shows a: 6 for 6 questions, so one more than actual amount)
{"a":6,"c":1,"ps":"","p":100,"s":60,"qd":true,"ql":[],"rr":true,"pq":true,"i":{"0":{"c":1,"k":1,"x":[1,2,4,5]},"1":{"c":1,"k":0,"x":[0,1,2]},"2":{"c":1,"k":1,"s":1},"3":{"c":1,"k":0,"s":1},"4":{"c":1,"k":1,"x":[5,4,0,3]}}},"6":{"c":1,"p":100,"i":{"0":{"c":1,"i":{"0":{"c":1}}},"1":{"c":1,"i":{"0":{"c":1}}},"2":{"c":1,"i":{"0":{"c":1}}},"3":{"c":1,"i":{"0":{"c":1}}},"4":{"c":1,"i":{"0":{"c":1}}},"5":{"c":1,"i":{"0":{"c":1}}}}}}


- The a - is how many questions (at the end plus 1?)
- P is how many points possible?
- S is how many points I have?
- K might be whether correct or not, but not sure