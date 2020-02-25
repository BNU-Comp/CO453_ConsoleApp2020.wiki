## Requirements Analysis
The program should ask the user whether they wish to convert miles to feet, or feet to miles.
![UCD Task 412](https://user-images.githubusercontent.com/11460300/74105579-0cf76800-4b57-11ea-905f-d9caa974884c.jpg)
## Software Design
![Task41](https://user-images.githubusercontent.com/11460300/74103826-40ca9180-4b47-11ea-8ff0-e05d34eee0a7.jpg)
# Program Implementation
![DistanceToFeet](https://user-images.githubusercontent.com/11460300/74103734-9f434000-4b46-11ea-8b7e-b7f151dd8e5b.jpg)
![DistanceToMiles](https://user-images.githubusercontent.com/11460300/74103735-a23e3080-4b46-11ea-8974-49e5e1bcc720.jpg)
# Testing
|  Test |Data   | Expected  |Actual   | Comment   |
|---|---|---|---|---|
| To Feet  | 1.0  | 5280  | 5280  |  ok |
| To Feet  | 10  | 52800  | 52800  |  ok |
| To Miles  | 5280  | 1.0  |  1 | no decimals displayed  |
| To Miles  | 52800  | 10.0  |  10 | no decimals displayed  |
| Errors  | 1 mile  | error msg  |  exception | no error handling code  |
# Success Evaluation
The program can convert miles to feet and vice versa, but it sometimes displays too many decimal places.  It will also crash if the user enters anything other than digits.
