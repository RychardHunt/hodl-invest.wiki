Project is separated into two main directories. 

***
https://hodl-invest.herokuapp.com/

https://github.com/RychardHunt/hodl-invest/tree/develop/client/hodl-invest

The client directory which contains our front-end code written in react.js and react-bootstrap. In order to run it on your local machine run the commands npm install and npn start. This should open up the front end client on local host at port 3000.
* The public directory contains the main index.html page with a simple root div that is managed by the react DOM along with an asset directory with all of our static images 
* The src directory contains all our jsx and css classes. React transpiles the .jsx classes into javascript which gets rendered into the DOM.


***
https://hodl-invest-server.herokuapp.com/

https://github.com/RychardHunt/hodl-invest/tree/develop/server/hodl-invest/src/main/java/com/kenny/hodlinvest

The server directory contains our back-end server API written in java and spring boot which the client makes api calls to. In order to run the server on your local machine just open the server directory in a Java IDE and run the main method contained in the class HodlInvestApplication.java. Now you can open the browser and go to http://localhost:8080/ where you should be able to see an instruction. Use the api documentation as reference along with [postman](https://www.getpostman.com/) to make HTTP requests to the server to see it in action.

* The controller directory has web controllers that are responsible for handling HTTP requests by calling on classes in service directory.

* The database directory contains the code for interacting with the database. Currently the database is an in memory database but will be migrated to a PostGresSQL database.

* The exceptions directory contains all the exceptions that will be sent as a response due to invalid HTTP requests.

* The model directory contains classes that define the structure of the objects.

* The service directory contains the list of classes that directly interact with the databases and gets called on by controllers.

* The util directory contains utility classes.

***

**hodl-invest server API documentation**
https://hodl-invest-server.herokuapp.com/
----

* **https://hodl-invest-server.herokuapp.com/api/v1/users/**


* **Method:**
  

  `GET`  

*  **URL Params**

   **Required:**

* **Data Params**

   **Required:**
   
 * **Sample Call:**

 ```
 var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("GET", "https://hodl-invest-server.herokuapp.com/api/v1/users/");
xhr.setRequestHeader("content-type", "application/json");
xhr.setRequestHeader("cache-control", "no-cache");

xhr.send(null);
 ```

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**

* **Data Params**

   **Required:**

   `username=[string]`
   `password=[string]`
   `name=[string]`
   `email=[string]`

* **Sample Call:**
```
var data = JSON.stringify({
  "username": "user",
  "name": "tyler",
  "email": "email@email.com",
  "password": "password"
});

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("POST", "https://hodl-invest-server.herokuapp.com/api/v1/users/");
xhr.setRequestHeader("Content-Type", "application/json");
xhr.setRequestHeader("Cache-Control", "no-cache");

xhr.send(data);
```  
* **https://hodl-invest-server.herokuapp.com/api/v1/users/{username}**

* **Method:**
  `GET`
  
*  **URL Params**

   **Required:**

   `username=[string]`

* **Data Params**

   **Required:**

* **Sample Call:**

```
var data = null;

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("GET", "https://hodl-invest-server.herokuapp.com/api/v1/users/zoro");
xhr.setRequestHeader("Content-Type", "application/json");
xhr.setRequestHeader("Cache-Control", "no-cache");

xhr.send(data);
```

* **Returns JSON:**

```
{
    "username": "zoro",
    "name": "kenny",
    "playMoney": 76909.33368264533,
    "transactions": [
        {
            "cryptocoin": {
                "ticker": "btc",
                "price": 6543
            },
            "amount": 5,
            "transactionType": "BUY",
            "timestamp": "2018-04-12T18:45:49.741"
        },
        {
            "cryptocoin": {
                "ticker": "eth",
                "price": 525
            },
            "amount": 3,
            "transactionType": "SELL",
            "timestamp": "2018-04-12T18:45:49.741"
        },
        {
            "cryptocoin": {
                "ticker": "BTC",
                "price": 7696.888772451555
            },
            "amount": 3,
            "transactionType": "BUY",
            "timestamp": "2018-04-12T19:02:54.113"
        }
    ],
    "portfolio": {
        "BTC": 3
    }
}
```

* **Method:**
  `DELETE`

*  **URL Params**

   **Required:**

   `username=[string]`


* **Data Params**

   **Required:**

   `token=[string]`


* **Sample Call:**

```
var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("DELETE", "https://hodl-invest-server.herokuapp.com/api/v1/users/ninja");
xhr.setRequestHeader("content-type", "application/json");
xhr.setRequestHeader("cache-control", "no-cache");

xhr.send(data);
```
 
* **https://hodl-invest-server.herokuapp.com/api/v1/users/{username}/transactions**

* **Method:**
  
  `GET`
  
*  **URL Params**

   **Required:**

   **Optional:**

* **Returns JSON:**
```
   [
    {
        "cryptocoin": {
            "ticker": "btc",
            "price": 6543
        },
        "amount": 5,
        "transactionType": "BUY",
        "timestamp": "2018-04-12T18:45:49.741"
    },
    {
        "cryptocoin": {
            "ticker": "eth",
            "price": 525
        },
        "amount": 3,
        "transactionType": "SELL",
        "timestamp": "2018-04-12T18:45:49.741"
    }
]
```

* **https://hodl-invest-server.herokuapp.com/api/v1/users/login**

* **Method:**
  
  `POST`

*  **URL Params**

   **Required:**

* **Data Params**

   **Required:**

   `username=[string]` 
   `password=[string]`

* **Sample Call:**
```
var data = JSON.stringify({
  "username": "zoro",
  "password": "fakepassword"
});

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("POST", "https://hodl-invest-server.herokuapp.com/api/v1/users/login");
xhr.setRequestHeader("content-type", "application/json");
xhr.setRequestHeader("cache-control", "no-cache");

xhr.send(data);
```

* **Returns JSON:**

```
   {
    "token": "bS30Kkpbwj8rvUXtWVZzOKzWGoJjyatLVF17397vNW329gY6wdqJDdlj8BrNhif3",
    "username": "zoro"
}
```

* **https://hodl-invest-server.herokuapp.com/api/v1/users/logout**

* **Method:**
  
  `POST`
  
  **URL Params**

   **Required:**

* **Data Params**

   **Required:**

   `token=[string]`

* **Sample Call:**
```
var data = JSON.stringify({
  "token": "id8qGYO1ClxCIBqZNfUTX9W5EzKgzWJ8unCXcbN3iuTh2qRPTNcYACk2GJKHdkOV"
});

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("POST", "https://hodl-invest-server.herokuapp.com/api/v1/users/logout");
xhr.setRequestHeader("content-type", "application/json");
xhr.setRequestHeader("cache-control", "no-cache");

xhr.send(data);
```


* **https://hodl-invest-server.herokuapp.com/api/v1/users/buy/{ticker}/{amount}**


* **Method:**

  `POST`  

  **URL Params**

   **Required:**
   
   `ticker=[string]`
   `amount=[double]`

* **Data Params**

   **Required:**

   `token=[string]`
   'username=[username]'
   
 * **Sample Call:**

```
var data = JSON.stringify({
  "token": "sBaDqq91QKYfPSILejlE7mlHttqbykbT2EgVZJrGqwroyci9rJRaBvW4WomKBXaD",
  "username": "user"
});

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("POST", "https://hodl-invest-server.herokuapp.com/api/v1/users/buy/xrp/500");
xhr.setRequestHeader("Content-Type", "application/json");
xhr.setRequestHeader("Cache-Control", "no-cache");

xhr.send(data);
```

* **https://hodl-invest-server.herokuapp.com/api/v1/users/sell/{ticker}/{amount}**


* **Method:**

  `POST`  

  **URL Params**

   **Required:**
   
   `ticker=[string]`
   `amount=[double]`

* **Data Params**

   **Required:**

   `token=[string]`
   'username=[username]'
   
 * **Sample Call:**

```
var data = JSON.stringify({
  "token": "sBaDqq91QKYfPSILejlE7mlHttqbykbT2EgVZJrGqwroyci9rJRaBvW4WomKBXaD",
  "username": "user"
});

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("POST", "https://hodl-invest-server.herokuapp.com/api/v1/users/sell/xrp/500");
xhr.setRequestHeader("Content-Type", "application/json");
xhr.setRequestHeader("Cache-Control", "no-cache");

xhr.send(data);
```


* **https://hodl-invest-server.herokuapp.com/api/v1/cryptocoins/{ticker}*


* **Method:**

  `GET`  

  **URL Params**

   **Required:**
   
   `ticker=[string]`

* **Data Params**

   **Required:**
   
 * **Sample Call:**

```
var data = null;

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("GET", "https://hodl-invest-server.herokuapp.com/api/v1/cryptocoins/BTC");
xhr.setRequestHeader("Content-Type", "application/json");
xhr.setRequestHeader("Cache-Control", "no-cache");
xhr.setRequestHeader("Postman-Token", "daead1f1-6344-42b5-89dc-92981df21b62");

xhr.send(data);
```



