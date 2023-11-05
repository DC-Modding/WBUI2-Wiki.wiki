## settings object

- The structure is as follows:
``` 
{
    "settings": {
        "OpenButton": 0,
        "HideIcon": false,
        "HideIconAfter": 60,
        "IconURL": "https://i.imgur.com/OZ6xOjY.png",
        "DisableIconText": false,
        "IconPosition": 0,
        "IconTextColor": 0,
        "OpenOnStart": true,
        "OpenOnStartOnlyNewPlayers": true,
        "UpdateInterval": 12
      },
```
- OpenButton: 0/1/2/3/4/5/6 (Default: 0) 
  - Determines the button the player needs to press to open the UI. 
  - 0=F1, 1=F2, 2=F3, 3=F4, 4=F5, 5=Delete, 6=Home
- HideIcon: true/false (Default: false) 
  - If true the icon in the bottom left corner vanishes after some time.
- HideIconAfter: Integer (Default: 60) 
  - Determines after how many seconds the icon vanishes.
- IconURL: "URL" (Default: "<https://i.imgur.com/OZ6xOjY.png>") 
  - You can upload a custom image for example at [**imgur**](http://imgur.com "imgur"). It will be used as the icon in the top left.
  - If you're using imgur follow these steps:
    - Click on the "New Post" button in the top left
    - Upload your image
    - Rightclick on the image and select "copy image address"
    - Paste this adress as the IconURL
- DisableIconText: true/false (Default:false) 
  - If true the text "F1 for Info" will not be displayed.
- IconPosition: 0/1/2/3 (Default:0) 
  - Set the position of the Icon.
  - 0=Top Left, 1=Top Right, 2=Bottom Right, 3=Bottom Left.
- IconTextColor: 0/1/2/3/4/5/6/7/8 (Default: 0) 
  - Sets the color of the "F1 For Info" text.
  - 0=Light Blue, 1=Red, 2=Green, 3=Blue, 4=Yellow, 5=Orange, 6=Violet, 7=Black, 8=White
- OpenOnStart: true/false (Default: true) 
  - If true the UI will open automatically after the player spawns.
- OpenOnStartOnlyNewPlayers: true/false (Default: true) 
  - If true the UI only opens automatically the first time the player spawns on the server.
- UpdateInterval: Integer (Default: 12) 
  - This value determines the time in hours the mod automatically pulls the JSON from the URL to update settings.

## tabs array

- The minimal structure is as follows:
```
    "tabs": [
      {
        "tab1": {
          "layout": 1,
          "buttontext": "1 Box layout",
          "title1": "title",
          "text1": "This text goes into the box",
          "imageurl": "https://i.imgur.com/mGt3cAF.png"
        }
      }
    ],
```
- For every additional object just count up on the object naming. e.g.:
```
    "tabs": [
      {
        "tab1": {
          "layout": 1,
          "buttontext": "1 Box layout",
          "title1": "title",
          "text1": "This text goes into the box",
          "imageurl": "https://i.imgur.com/mGt3cAF.png"
        }
      },
      {
        "tab2": {
          "layout": 1,
          "buttontext": "1 Box layout",
          "title1": "title",
          "text1": "This text goes into the box",
          "imageurl": "https://i.imgur.com/mGt3cAF.png"
        }
      }
    ],
```
- There is no theoretical limit on how many tabs*n* objects you could add. You'll hit the end of the UI at some point tho.

## tab*n* object

- The minimal structure is as follows:
```
        "tab1": {
          "layout": 1,
          "buttontext": "1 Box layout",
          "title1": "title",
          "text1": "This text goes into the box",
          "imageurl": "https://i.imgur.com/mGt3cAF.png"
        }
```
- The maximum structure is as follows:
```
        "tab4": {
          "layout": 4,
          "buttontext": "4 Box layout",
          "title1": "Top left title",
          "title2": "Top right title",
          "title3": "bottom left title",
          "title4": "bottom right title",
          "text1": "This text goes into the top left box",
          "text2": "This text goes into the top right box",
          "text3": "This text goes into the bottom left box",
          "text4": "This text goes into the bottom right box",
          "imageurl": "https://i.imgur.com/mGt3cAF.png"
        }
```
- layout: 1/2/3/4
  - Set one of the four different layouts.  
    - Layout 1  
      ![Layout 1](https://i.imgur.com/YZd8Nfj.png)
    - Layout 2  
      ![Layout 2](https://i.imgur.com/zMqAHOe.png)
    - Layout 3  
      ![Layout 3](https://i.imgur.com/8Ydlkty.png)
    - Layout 4  
      ![Layout 4](https://i.imgur.com/3KqyOoN.png)
- imageurl
  - You can upload a custom image for example at [**imgur**](http://imgur.com "imgur").
  - If you're using imgur follow these steps:
    - Click on the "New Post" button in the top left
    - Upload your image
    - Rightclick on the image and select "copy image address"
    - Paste this adress as the imageurl
- text*n*
  - To pass the JSON validation, use "\n" to generate newlines.
  - Special characters like `"` have to be escaped with a `\`.
### buttontext / title*n* / text*n* coloring
  - The font color of these keys/values can be changed with a special syntax:
    - This would be <TextStyle.Red>Red text</>
    - This would be <TextStyle.Green>Green text</>
    - This would be <TextStyle.Blue>Blue text</>
    - This would be <TextStyle.Yellow>Yellow text</>
    - This would be <TextStyle.Orange>Orange text</>
    - This would be <TextStyle.Violet>Violet text</>
    - This would be <TextStyle.White>White text</>
    - This would be <TextStyle.Black>Black text</>
  - Only the text between `<TextStyle.Red></>` will be colored. The rest will be the default light blue.

## links array

- The minimal structure is as follows:
```
    "links": [
      {
        "link1": {
          "text": "Link to Wiki",
          "url": "https://github.com/DC-Modding/WBUI2-Wiki/wiki"
        }
      }
    ]
```
- There is no theoretical limit on how many link*n* objects you could add. You'll hit the end of the UI at some point tho.

## link*n* object

- The strucutre is as follows:
```
        "link1": {
          "text": "Link to Wiki",
          "url": "https://github.com/DC-Modding/WBUI2-Wiki/wiki"
        }
```
- Text can be colored just like [the other](https://github.com/DC-Modding/WBUI2-Wiki/wiki/Json-structure/_edit#buttontext--titlen--textn-coloring)