Welcome to the weather_oracle wiki!

# Basic Usage

The main usage of this project is through the GET request 

`/weather?plz={plz}`

With this request we get a JSON file with the calculated average tempereature at a certain place or PLZ in Switzerland

For example the Request:

`/weather?plz=4500`

Gives us the following result:

![JSON File](https://user-images.githubusercontent.com/48989154/145121557-ae823f23-f50b-437a-8153-7c6e9bc96144.PNG)

## Testing the Sources

We can also Test each Source seperately on the main. This is done periodically, if the Checkmark is seen behind a source this source is active and responding. If a Cross is presented the source is currently down.

![Main](https://user-images.githubusercontent.com/48989154/145121696-6b01b6d9-52b1-4683-9d45-c4914b362846.PNG)

With the Input field underneath the sources a request can be sent to each of them. The answer will be printed right under the Search Button 

![ManualSearch](https://user-images.githubusercontent.com/48989154/145122394-a0b1918d-3ca4-4dea-95a8-a8152fd06049.PNG)
