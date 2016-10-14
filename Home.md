Android App API overview:

_BASE URL:_ base
## LOGIN:
**URL**: base/login <br/>
**TYPE**: POST <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _password:_ user_password <br/>

**RESPONSE**: <br/>`{"status" : status_code,"message" : status_message,"user" : {"auth_token" : authentication_token, "name" : user's_name, "email" : email, "reg_no" : user_reg_no, "phone" :user_phone_number ,"block_room" :user_block_room,  "gender" : m/f, "linkedin" : linkedin_url, "github" : github_url, "behance" : behance_url, "isAdmin" : true/false, "skills" : [string-array of skills],"slot_last_used" : *slot_countdown_time,"slot_tries" : times_slot_triggered}, "team" : { "name" : team_name, "members" : [object array of members with format ->{ "name" :member_name, "position" : member_position, "status" : member_status}]}}`

**example**:<br/>
email : <email>
password : <password>

***

## TIMELINE:
**URL**: base/timeline <br/>
**TYPE**: GET <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _auth_token:_ authentication_token <br/>

**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message, "timeline" : [object-array of events of format-> { "title" : title_of_event,"start_time" : DDMMYYYYThh:mm (in 24 hrs format), "end_time" : DDMMYYYYTHH:MM (in 24 hrs format), "description": event_description, "image_url": event_image_url_else_null }]}`

***

## SPEAKERS:
**URL**: base/speakers <br/>
**TYPE**: GET <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _auth_token:_ authentication_token <br/>

**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message, "speakers" : [object-array of speakers of format-> { "name" : name_of_the_speaker, "description": speaker_description, "image_url": event_image_url_else_null,"designation":speaker_designation_with_company_name }]}`

***


## FAQ:
**URL**: base/faq <br/>
**TYPE**: GET <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _auth_token:_ authentication_token <br/>
  * 
**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message, "faqs" : [object-array of faqs of format-> { "question" : question_description, "answer": question's_answer}]}`


***

## API ASSIGNED:
**URL**: base/allapis <br/>
**TYPE**: POST <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _auth_token:_ authentication_token <br/>
  * category :_ <category> <br/>

**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message, "apis" : [object-array of apis of format-> { "name" : api_name, "url": url_of_documentation, "logo" : api_logo_else_null }]}`

***

## SLOT MACHINE:
**URL**: base/slot <br/>
**TYPE**: POST <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _auth_token:_ authentication_token <br/>
  * _number_of_tries:_ times_slot_triggered <br/>
  * _slots:_ slot1,slot2,slot3 (separated by comma) <br/>
  * _winner:_ isWinner <br/>
**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message, "slot":{"winner" : true/false}]}`

***

## SLOT MACHINE:
**URL**: base/teamapis <br/>
**TYPE**: POST <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _auth_token:_ authentication_token <br/>
**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message, "apis":[api1,api2]}`

***

## LOGOUT:
**URL**: base/logout <br/>
**TYPE**: POST <br/>
**PARAMS**: <br/> 
  * _email:_ user_email <br/>
  * _auth_token:_ authentication_token <br/>

**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message}`


***

## Get Coupons:
**URL**: base/coupons <br/>
**TYPE**: POST <br/>
**PARAMS**: <br/> 
  * _auth_token:_ authentication_token <br/>

**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message,"coupons":[{
         "code" : "<sha.hashed.string>",
         "couponType" : "<dinner/snaks/lunch>",
         "used" : "<true/false>"
     }]}`
***

## Redeem Coupons:
**URL**: base/redeemCoupon <br/>
**TYPE**: POST <br/>
**PARAMS**: <br/> 
  * _auth_token:_ authentication_token of admin <br/>
  * _coupon:_ coupon code from qr <br/>

**RESPONSE**: <br/>
    `{"status" : status_code, "message" : status_message}`
***

### Some JSON field marked with star

* slot_countdown_time: User can trigger the slot machine only after few interval of time. Every time he/she triggers, the countdown will sync with server. Even if user logout from app, next time he logs in, the timer begins from synced time. At start the value from server will be 0.

<h4><b>Please be strict with the parameter names, format and sequence. </b> </h4>



 
   


