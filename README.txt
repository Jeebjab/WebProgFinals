Steps on setting up 
( assuming nodejs, mongodb, postman are installed correctly) 

- import entire proj folder to vsc
- open terminal cd to backend-orms
- run npm install 
- npm run dev 
Paste in .env if needed

PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017
MONGODB_NAME=Retailerss
JWT_SECRET=13bb59b6997dab9c
JWT_REFRESH_SECRET= d17f70ddf6c8eea3451412b8d5df3770620a7a73a0f655604d5c12295385c1f6
CORS_ORIGIN=http://localhost:5173
  

-- **Should successfully connect to MongoDB
In MongoDB
- Make new connection and paste localhost link inside. 
--> mongodb://localhost:27017

Running Front End
-cd to frontend-orms
-run npm install
-run npm run dev
- click on localhost5137 link 
