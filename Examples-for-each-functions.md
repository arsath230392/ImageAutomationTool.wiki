The src/arsath/imageOperationsCore/BasicOperations.java Class contains the common user operations like click,hover,send Keys,Send Combo Keys. We can also create a method to read text using system clipboard.

1) Sending Combination Keys
Example code : 
BasicOperations.sendComboKeys("E:\\workspace\\GIT\\ImageAutomationTool\\ImageAutomationTool\\Sample image\\txtlabel.PNG", 10, 300, 0,KeyEvent.VK_CONTROL, KeyEvent.VK_A);

**In the above code**

**Param 1:** The sub image target captured as an image file. e.g. take a snapshot of text label(say user name) and save it as an image. This image will help the tool to locate the chrome image in the current screen view.
**Param 2:** Max timeout in secs. This is the maximum threshold time the tool will wait for the image to appear.
**param 3:** offsetX. this parameter allows you to target a location nearby to the input image. The reason being a text box is identified using its label. so we use the label as a reference and say for example 300 pixels to the right of the label the text box is present. it can also have -300, which implies the text box is to the left of the label.
**param 4:** offsetY. this parameter is similar to  offsetX. it can target the region above and below the input image.
**param 5 and 6:** the combination key operations to be performed.


**Other functions have similar parameters. The parameter description of each method is available as comment in the 'BasicOperations' class file.**
