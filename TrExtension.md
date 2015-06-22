# TrExtension - Translation Extension
- show string resource reflecting language setting.
- 'Assembly' property, static resouce, dynamic resource, and root element can be used to specify assembly name.

| Item                | Runtime | Design mode    |
| ------------------- | ------- | -------------- |
| 'Assembly' property | Work    | Work           |
| static resouce      | Work    | **Don't work** |
| dynamic resource    | Work    | Work           |
| root element        | Work    | **Don't work** |

- XAML  
![TrExtension_XAML](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/SS/TrExtension_XAML.png "TrExtension_XAML")
- Runtime  
![TrExtension_Runtime](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/SS/TrExtension_Runtime.png "TrExtension_Runtime")
- Design mode  
![TrExtension_DesignMode](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/SS/TrExtension_DesignMode.png "TrExtension_DesignMode")

## Link
- [XAML のマークアップ拡張を使った WPF での国際化 | プログラマーズ雑記帳](http://yohshiy.blog.fc2.com/blog-entry-242.html)
- [c# - Accessing "current class" from WPF custom MarkupExtension - Stack Overflow](http://stackoverflow.com/questions/3047448)
- [c# - IRootObjectProvider not available in Designer? - Stack Overflow](http://stackoverflow.com/questions/6466587)