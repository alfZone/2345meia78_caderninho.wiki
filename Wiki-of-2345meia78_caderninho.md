# Introduction

The main purpose of this app is to provide a contact book.
It's my first android project and I present simple solutions.
The app is multilingual, but it is not a full translation.
Data is not persistent.


# Composition

This project have 5 activities

1. SplashActivity
1. LoginActivity
1. MainActiviy
1. DetalheActivity
1. SobreActivity
1. AlterarActivity

Also include a class Contato

# DetalheActivity

the purpose of this activity is to display all information about a contact. We can edit, delete, create new and call to the phone


# AlterarActivity
The purpose of this activity is to change the access pin for the app

## PIN

To control the access to the app there is a PIN. By default the pin is 1234.
The pin is saved using a Shared Preference. This solution is not the best way to doit but is a easy way.
Is need to create an empty "PIN" string in res/values/strings.xml
 
`<string name="pin" translatable="false"></string>`

# class Contato

This is a class for collect information about a contact. Register name, email, phone, url for photo and address.
