### localhost:3000/

**type:** GET
**description:** shows home page.

***

### localhost:3000/api/signup

**type:** POST

**description:** creates an user.

**FormValues:**
* name: Name of the user
* email: Email of the user
* password: Password of the user
* type: The user type. Can be ADMIN or NORMAL
* bday: The user birth day
* bmonth: The user birth month
* byear: the user birth year

***

### localhost:3000/api/signin

**type:** GET

**description:** logs an user in, returning an access token.

**FormValues:**
* email: Email of the user
* password: Password of the user

***

### localhost:3000/api/buybc

**type:** POST

**description:** buys bitcoins

**Headers:**
* token

**FormValues:**
* currency: The currency being used to buy bitcoins (USD or BRL)
* bitcoins: The number of bitcoins to be bought
* day: The transaction's day
* month: The transaction's month
* year: The transaction's year

***

### localhost:3000/api/sellbc

**type:** POST

**description:** sells bitcoins

**Headers:**
* token

**FormValues:**
* currency: The currency being used to sell bitcoins (USD or BRL)
* bitcoins: The number of bitcoins to be sold
* day: The transaction's day
* month: The transaction's month
* year: The transaction's year

***

### localhost:3000/api/getReportsByUser

**type:** GET

**description:** gets a report of all transactions made by a certain user.

**Headers:**
* token

**FormValues:**
* userID: The ID of the user used to filter the reports.

***

### localhost:3000/api/getReportsByDate

**type:** GET

**description:** gets a report of all transactions made in a certain date.

**Headers:**
* token

**FormValues:**
* day: The transaction's day
* month: The transaction's month
* year: The transaction's year


	

