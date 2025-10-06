# Project 2 - Authentication
## Description:
This assignment will focus on the implementation of robust authentication protocols. The objective is for students to develop a new protocol and a related Web application to explore it.
* For the previous delivery our group created an online movie review website where you can register yourself as a user and login, search movies by title, create reviews and give ratings to existing movies.
* In this delivery the group developed an UAP that consists of a server and a web interface and implemented a challenge-response authentication protocol. The previous Web Application was also modified to support this protocol.

## Project delivery:
* [uap](uap): contains the UAP, including instructions to run it
* [app_auth](app_auth): contains the Web Application with the extended authentication protocol, including instructions to run it
* [uap_server](uap_server): contains the UAP server, including instructions to run it
* [database_UAP](database_UAP): contains the necessary script to create the UAP database
* [database_WebApp](database_WebApp): contains the necessary script to create the Web Application database

## Recommended Usage:
### 1. Setup:
  1. Go inside the [app_auth](app_auth) folder and follow the [howToRun.txt](app_auth/howToRun.txt)
  2. Go inside the [uap_server](uap_server) folder and follow the [howToRun.txt](uap_server/howToRun.txt)
  3. Go inside the [uap](uap) folder and follow the [howToRun.txt](uap/howToRun.txt)
### 2. Test:
  1. Register an account in the Web Application (Movie Review Website)
2. Open the UAP client interface, generate Authentication Key and then:
   1. Login using the Authentication Key
   2. Link the account credentials that you registered yourself with in the Movie Review Website
3. Log in the Movie Review Website by choosing "Authenticate with UAP"
   - You will be redirected to an UAP endpoint and asked to enter your Authentication Key
   - The implemented Challenge-Response Authentication Protocol will then be ran and:
      - If successful, you will be redirected to the Movie Review Website and automatically logged in
      - If not successful, you will be presented with a failure message

## Testing:
Tested and fully functional on Ubuntu 20.04 x86_64 system with:
* Python 2.7.18
* Python 3.8.10

## Authors:
*  89078 - Luis Filipe  - <luiscouto10@ua.pt> 
*  89082 - António Ferreira - <ajferreira@ua.pt> 
*  93245 - Lucas Matos - <lucasmatos9@ua.pt> 
