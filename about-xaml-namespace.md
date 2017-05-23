WPF 프로젝트를 생성하면 기본적으로 작성되는 XAML 문서에 대한 설명이다.

```csharp
<Window x:Class="WpfApplication1.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:local="clr-namespace:WpfApplication1"
        mc:Ignorable="d"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        
    </Grid>
</Window>

```
- <Window> </Window>
'Window' 라는 루트 엘리먼트로 시작된다. XAML이 따르는 XML 문법 특징으로써 하나의 루트 엘리먼트를 꼭 포함하여야 한다.

<Page>, <UserControl>등으로도 사용되며, 엘리먼트에 해당하는 속성과 폼이 로드될 때의 이벤트 핸들러를 등록할 수 있다.

- x:Class="WpfApplication1.MainWindow"



- http://alleysark.tistory.com/95
- https://msdn.microsoft.com/ko-kr/library/ms747086(v=vs.110).aspx
- http://crystalcube.co.kr/138
- http://egloos.zum.com/himskim/v/1589286
- http://isfry.tistory.com/91
- http://iopeni.tistory.com/48

