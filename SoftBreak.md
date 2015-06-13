# SoftBreak
- realize 'Word Break' and 'Soft Hyphen' in Label of RibbonButton.
- 'Word Break' tag &#x5b;&#x5b;WBR]] will be space when the button is large, and it will be empty when the button is small.
- 'Soft Hyphen' tag &#x5b;&#x5b;SHY]] will be hyphen when the button is large, and it will be empty when the button is small.

## Constant
- WordBreakTag: string
- SoftHyphenTag: string

## Sample
- XAML  
![XAML](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/SS/SoftBreakXaml.png "XAML")
- Large Icon  
![Large Icon](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/SS/SoftBreakLarge.png "Large Icon")
- Small Icon  
![Small Icon](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/SS/SoftBreakSmall.png "Small Icon")

## Links
- [c# - Wrapping text in TextBlock - Stack Overflow](http://stackoverflow.com/questions/11451312)