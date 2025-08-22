 Done on api-final-capstone
 /controls/reset  --> resets the databse
 /controls/sampledata --> shows the sample data along with apis documentation
 In burp install extension --> content type converter

 - explore application
 - register and login multiple accounts
 - note the sessionids for each account
 - login to same account multiple times and notice changes in session ids and analyze
 - capture request in burp send to sequencer, highlight the session id placement, in analysis options tick for base64 encryption
 - and attack
 - analyse now
 - write scripts and take the session over
 - there is a api to check auth
 - try invalid token
 - try previous token after generating new token 
 - inspect get recipes api
 - try changing parameters
 - empty parameters return private recipes as well

- in samplesdata sheet we have post recipe api but in swagger we dont have it, we have put api
- try both apis
- try if you can edit other persons recipe
- in the put request we need to input url for original request look for ssrf here
- see the uptime api
- fuzz for other actions


Answer
- internal apis fuzzing revealed users endpoint
- internal apis are not accessible directly
- in put request ssrf is successful so if input the internal api there we can retrieve results from it
- we get username and password of admin user
- we can see userlevel parameter we can try for mass assignment
- admin registration successful
- there was one admin api we can now access that
