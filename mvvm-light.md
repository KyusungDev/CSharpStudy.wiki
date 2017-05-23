## MVVM Light 
Laurent Bugnion이 만든 MVVM 패턴을 위한 기본적인 내용을 제공하는 라이브러리

## MVVM Light 요소

##### GalaSoft.MvvmLight
Observable 객체 생성에 사용되는 ObservableObject 와 ViewModel의 데이터 바인딩에 사용되는 ViewModelBase 클래스가 포함되어 있다.

##### GalaSoft.MvvmLight.Command
ICommand 인터페이스를 구현한 RelayCommand 클래스와 TriggerAction 추상클래스를 구현한 EventToCommand  클래스가 포함되어 있다.

##### GalaSoft.MvvmLight.Helpers
다른 클래스에서 사용하는 헬퍼 클래스와 인터페이스가 포함되어 있다.

##### GalaSoft.MvvmLight.Ioc
IoC 컨테이너를 사용하는데 필요한 클래스가 포함되어 있다.

##### GalaSoft.MvvmLight.Messaging
서로 다른 클래스(같은 ViewModel) 사이의 통신을 처리하는 Messenger 클래스와 DialogMessage 표시하는 클래스등이 포함되어 있다.

##### GalaSoft.MvvmLight.Threading
Background 스레드와 UI 스레드 사이의 통신을 위해 사용되는 DispatcherHelper 클래스가 포함되어 있다.



## GalaSoft.MvvmLight
`ObservableObject` : INotifyPropertyChanged 인터페이스를 구현한 클래스로 Object에 사용된다.
일반적으로 간략히 구현하면 아래와 같다.

```csharp
public class ObservableObject : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void RaisePropertyChanged<T>(ref T field, T value, Expression<Func<T>> property)
    {
        if (!object.ReferenceEquals(field, value))
        {
            field = value;
            this.OnPropertyChanged(property);
        }
    }

    protected virtual void OnPropertyChanged<T>(Expression<Func<T>> changedProperty)
    {
        if (PropertyChanged != null)
        {
            string name = ((MemberExpression)changedProperty.Body).Member.Name;
            PropertyChanged(this, new PropertyChangedEventArgs(name));
        }
    }
}
```

`ViewModelBase` : INotifyPropertyChanged 인터페이스를구현한 클래스로 ViewModel에 사용된다.
일반적으로 간략히 구현하면 아래와 같다.

```csharp
public class ViewModelBase : INotifyPropertyChanged
{
	public event PropertyChangedEventHandler PropertyChanged;

	protected virtual void Set<T>(ref T member, T val, [CallerMemberName] string propertyName = null)
	{
		if (object.Equals(member, val))
			return;

		member = val;
		PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
	}

	protected virtual void OnPropertyChanged(string propertyName)
	{
		PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
	}
}
```

### GalaSoft.MvvmLight.Command
`RelayCommand` : ICommand 인터페이스를 구현한 클래스로 Command에 사용된다. 일반적으로 간략히 구현하면 아래와 같다.
```csharp
public class RelayCommand : ICommand
{
	Action _TargetExecuteMethod;
	Func<bool> _TargetCanExecuteMethod;

	public RelayCommand(Action executeMethod)
	{
		_TargetExecuteMethod = executeMethod;
	}

	public RelayCommand(Action executeMethod, Func<bool> canExecuteMethod)
	{
		_TargetExecuteMethod = executeMethod;
		_TargetCanExecuteMethod = canExecuteMethod;
	}

	public void RaiseCanExecuteChanged()
	{
		CanExecuteChanged(this, EventArgs.Empty);
	}

	public event EventHandler CanExecuteChanged = delegate { };

	public bool CanExecute(object parameter)
	{
		if (_TargetCanExecuteMethod != null)
			return _TargetCanExecuteMethod();

		if (_TargetExecuteMethod != null)
			return true;

		return false;
	}

	public void Execute(object parameter)
	{
		if (_TargetExecuteMethod != null)
		{
			_TargetExecuteMethod();
		}
	}
}
```

`EventToCommand` : TriggerAction 추상 클래스를 구현한 클래스
```csharp
TODO!
```

### GalaSoft.MvvmLight.Helpers 
Skip

## GalaSoft.MvvmLight.Ioc
SimpleIoc 라는 IoC 컨테이너를 제공한다.

##### IoC (Inversion of Control : 제어의 역전)
IoC는 프레임워크가 정의한 추상(인터페이스 또는 추상 클래스)을 클라이언트 코드로 구현하고 구현된 객체를 프레임워크에 전달하여

프레임워크가 제어를 하게 함으로써 클라이언트 코드로부터 제어의 수를 줄이게 하는 것을 의미한다.

모든 제어를 클라이언트 코드가 가진 구조와 비교해서 프레임워크가 제어를 가지는 것을 제어가 역전되었다고 말한다.

IoC라는 용어는 직관적이지 못하기 때문에 외부에서 객체를 생성하여 객체간의 의존성을 만든다는 의미로 
**Dependency Injection(DI : 의존성 주입)**으로도 불린다.

IoC 설계를 위해 객체를 생성하고 관리하는 컨테이너를 **IoC 컨테이너**라고 부른다.

MVVM Light는 `SimpleIoc`라는 IoC 컨테이너를 제공하여 DI 사용을 돕는다.

<br />
자주 사용되는 의존성 주입 방법은 세가지가 있다.
1. 생성자를 이용한 의존성 삽입 (Constructor Injection)
2. Setter() 메소드를 이용한 의존성 삽입 (Setter Injection)
3. 초기화 인터페이스를 이용한 의존성 삽입 (Interface Injection)

```csharp
// Constructor Injection
public class Customer
{
    private IAddress _address;
    public Customer(_address obj)
    {
        _address = obj;
    }
}
```
```csharp
// Setter method injection
public class Customer
{
    private IAddress _address;
    public IAddress Address
    {
        set  {   _address = value;   }
    }
}
```
```csharp
// Interface based Dependency Injection
interface IAddressDI
{
    void setAddress(IAddress obj);
}

public class Customer : IAddressDI
{
    private IAddress _address;
    public void setAddress(IAddress obj)
    {
        _address = obj;
    }
}
```
##### GreenScanner에서 Dependency Injection
GreenScanner에서는 아래와 같은 방법으로 DI를 사용하고 있다.
XAML 초기화시에 Path를 이용해 ViewModelLocator로 부터 MainViewModel을 생성하여 DataContext에 바인딩 한다.

```csharp
DataContext="{Binding Path=MainVM, Source={StaticResource ViewModelLocator}}"
```

ViewModelLocator는 ServiceLocator와 IoC 컨테이너인 SimpleIoc를 이용해서 구현되어있는데,

ServiceLocator를 통해 IoC 컨테이너를 Singleton으로 유지하고 SimpleIoc에 ViewModel 클래스를 등록하고, 

요청시에 ServiceLocator를 통해 SimpleIoc로 부터 해당 클래스 타입으로 생성된 인스턴스를  건네받는 형태다.

```csharp
public ViewModelLocator()
{
	ServiceLocator.SetLocatorProvider(() => SimpleIoc.Default);          
	SimpleIoc.Default.Register<MainViewModel>();
	// ...
}

public MainViewModel MainVM
{
    get  {  return ServiceLocator.Current.GetInstance<MainViewModel>();  }
}
```

- Service Locator Pattern (https://msdn.microsoft.com/en-us/library/ff648968.aspx)
- Container and Services (https://msdn.microsoft.com/en-us/library/ff921105(v=pandp.20).aspx)
- ServiceLocator vs Dependency Injection (http://www.developmentalmadness.com/2009/11/02/mvvm-with-prism-101-ndash-part-5b-servicelocator-vs-depdency/)

### GalaSoft.MvvmLight.Messaging
Object 간 통신을 지원하는 IMessenger 인터페이스 구현한 Messenger 클래스를 제공한다.

주로 ViewModel간 통신을 위해 사용되며, 모든 ViewModel과 연관되지 않고 통신이 가능하다.

Messenger는 기본적으로 DefaultMessenger가 ViewModelBase 에서 생성되게 되고 기본적으로 이 메신저의 Instance를 사용하게 된다. 

하지만 ViewModelBase의 생성자에 Messenger 인스턴스를 새로 넣어줄 경우 이 Messenger 인스턴스가 해당 ViewModel의 Messaging 을 책임지게 된다. 

Messenger는 Mediator 패턴으로 구현되어 있다.

<br />
아래는 ButtonMessage를 생성하여 메시지를 등록하고 보내는 예제다.

```csharp
namespace MvvmLightMessenging.Messages
{
    public class ButtonMessage
    {
        public string ButtonText { get; set; }
    }
}
// another View
private void ButtonBase_OnClick(object sender, RoutedEventArgs e)
{
    Messenger.Default.Send(new ButtonMessage() { ButtonText = "Button Pressed!" });
}

// MainViewModel
Messenger.Default.Register(this, (message) =>
{
    this.Data = message.ButtonText;
});
```

###### MVVM Light Messenger 
http://dotnetpattern.com/mvvm-light-messenger

http://wbsimms.com/mvvm-light-toolkit-messaging-example/

######  Mediator Pattern 
https://en.wikipedia.org/wiki/Mediator_pattern

http://copynull.tistory.com/145

http://www.dofactory.com/net/mediator-design-pattern


### GalaSoft.MvvmLight.Threading
쓰레드간 통신을 위해 제공되는 Dispatcher의 Wrapper 클래스인 DispatcherHelper 클래스를 제공한다.

유효성 검사와 쓰레드 소유 상태에 따라서 메서드를 다르게 호출하는 부분이 구현되어 있다.

```csharp
public static class DispatcherHelper
{
	public static Dispatcher UIDispatcher { get; private set; }

	public static void CheckBeginInvokeOnUI(Action action)
	{
		if (action == null)
		{
			return;
		}

		CheckDispatcher();

		if (UIDispatcher.CheckAccess())
		{
			action();
		}
		else
		{
			UIDispatcher.BeginInvoke(action);
		}
	}

	private static void CheckDispatcher()
	{
		if (UIDispatcher == null)
		{
			var error = new StringBuilder("The DispatcherHelper is not initialized.");
			error.AppendLine();
			error.Append("Call DispatcherHelper.Initialize() in the static App constructor.");
			throw new InvalidOperationException(error.ToString());
		}
	}
  
	public static DispatcherOperation RunAsync(Action action)
	{
		CheckDispatcher();
		return UIDispatcher.BeginInvoke(action);
	}

	public static void Initialize()
	{
		if (UIDispatcher != null  && UIDispatcher.Thread.IsAlive)
		{
			return;
		}
		
		UIDispatcher = Dispatcher.CurrentDispatcher;
	}

	public static void Reset()
	{
		UIDispatcher = null;
	}
}
```
