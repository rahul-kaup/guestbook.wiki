# Readme

## Overview
This is a guestbook application which can be used to accept and store messages in the form of a text or an image from a guest.

## Features
* A guestbook entry can be an image or text
* Guest users need to login to write an entry
* Administrator can view, edit, approve or delete entries

## Technologies Used
* Java with Spring (Security, MVC, JPA, Test)
* Bootstrap, Thymeleaf
* Maven

## Prerequisites to run application
* Java Runtime Environment
* MySQL Database
* Maven

## Command to test application and generate code coverage reports
`mvn clean test jacoco:report`
Test report: target\site\surefire-report.html
Code coverage report: target\site\jacoco\index.html


## Command to run application
`mvn spring-boot:run`

## Default Application URL
`http://localhost:8080/guestbook`

## Default credentials
Admin Role: admin@guesbook.com/pass
User  Role: user@guesbook.com/pass

| Username            | Password | Role  |
| :---:               | :---:    | :---: |
| admin@guestbook.com | pass     | Admin |
| user@guestbook.com  | pass     | User  |
