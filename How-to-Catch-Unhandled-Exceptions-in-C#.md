The .NET Framework provides a couple events that can be used to catch unhandled exceptions. You only need to register for these events once in your code when your application starts up. For ASP.NET, you would do this in the Startup class or Global.asax. For Windows applications, it could be the first couple lines of code in the Main() method.

`static void Main(string[] args)`
`{`
  `Application.ThreadException += new ThreadExceptionEventHandler(Application_ThreadException);`
  `AppDomain.CurrentDomain.UnhandledException += new UnhandledExceptionEventHandler(CurrentDomain_UnhandledException);`

  `string fileContents = File.ReadAllText(args[0]);`
  `//do something with the file contents`
`}`

`static void Application_ThreadException(object sender, ThreadExceptionEventArgs e)`
`{`
  `// Log the exception, display it, etc`
  `Debug.WriteLine(e.Exception.Message);`
`}`

`static void CurrentDomain_UnhandledException(object sender, UnhandledExceptionEventArgs e)`
`{`
  `// Log the exception, display it, etc`
  `Debug.WriteLine((e.ExceptionObject as Exception).Message);`
`}`

MORE: [AppDomain.UnhandledException Event](https://msdn.microsoft.com/en-us/library/system.appdomain.unhandledexception.aspx)