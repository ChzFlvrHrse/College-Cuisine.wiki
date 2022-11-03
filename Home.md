## College Cuisine

Welcome to the College Cuisine wiki!

The College Cuisine Project is a clone of [Cooking by NY Times]( that is centered around sharing and looking at affordable recipes for the monetarily tight college kid! Users can browse recipes and find the ones that sound better than the stale lunches their on campus chefs haplessly provide.

# Tech Stack

  Frameworks, Libraries, and Platform:

  ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Redux](https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white) ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) 	![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)

  Database:

  ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)

  Hosting:

  ![Heroku](https://img.shields.io/badge/heroku-%23430098.svg?style=for-the-badge&logo=heroku&logoColor=white)


## How to run Locally

* Clone/download the repo

* Open two terminals, in one cd into the backend and the other cd into the frontend

* In the backend run pipenv install -r requirements.txt

* Still in the backend run pipenv shell then run flask run

* In the frontend run npm install and run npm start

## Environment Info
```
PORT=8000
DB_FILE=db/dev.db
JWT_SECRET=«generate_strong_secret_here» 
JWT_EXPIRES_IN=604800
```