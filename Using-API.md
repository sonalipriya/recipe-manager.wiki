## API requests and responses

### Registration

#### Request:

    http://serverdomain/foldername/api/?action=registration&user_email=some@email.com&user_name=username&user_pass=someDecentPassword

#### Response:

  Success:

    {
    "status": "Success"
    }


  Failure:
  
Email exists:

    {
     "error": {
     "err_code": 0,
     "err_desc": "This email is already registered."
      }
    }

Username exists:

    {
    "error": {
    "err_code": 1,
    "err_desc": "This username is taken."
       }
    }

Blank fields:

    {
    "error": {
    "err_code": 2,
    "err_desc": "Please enter the details."
        }
    }

Query fail:

    {
    "status": "Failed",
    "error": {
    "err_code": 2,
    "err_desc": "Query failed. Server error."
       }
    }