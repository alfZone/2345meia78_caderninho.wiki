# Introduction

The main purpose of this app is to provide a contact book.
It's my first android project and I present simple solutions.
Data is not persistent.

# Composition

# AlterarActivity
The purpose of this activity is to change the access pin for the app

## PIN

To control the access to the app there is a PIN. By default the pin is 1234.
The pin is saved using a Shared Preference. This solution is not the best way to doit but is a easy way.
Is need to create an empty "PIN" string in res/values/strings.xml
 
`<string name="pin" translatable="false"></string>`