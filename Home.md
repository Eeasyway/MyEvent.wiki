

MyEvent Design Analysis

OPERATIONS login logout register edit upload media select category display data estimate cost

ACTOR INFORMATION name contact address media

INTERFACES

ADMIN VISITOR USER

DATA STORAGE

tables user_info: name,id,year,address,phone services: id,name media: id,filename rank: id,num_reviews

Implementation

class user:

name
contact
address
media

login
    form to collect data(language)
    validates
    query database
    reject or accept
   keeps trac of trias
  password reset
    set session cookie
  take to user space
    
logout
     unset cookie
register
     form to coect data
     validates fieds
     query database to insert data
edit
      form to collect data
     validates fields
     query database to insert data
upload media
    file chooser to select file
  
select category
   drop down list of categories
   auto queries database wen selected
display data
  displays photo/details in rows
estimate cost
   sums up selected items in a list

STRUCTURE

SITEWIDE header footer navigation

-index

    top row(full length): slide of events navigation links *middle row(3 columns above/3 below) *bottom row: footer -about us 
-contact us 
-browse services

