It is possible to easily (with couple of code lines) create a simple Echo server:

`

    XmlConfigurator.Configure();
    _logger = LogManager.GetLogger(typeof(TestTcpServer));
    _echoServer = new EchoTcpServer(LocalHost, EchoServerPort, _logger, true);
    _echoServer.Start();

    // when server finished, we must stop it
    _echoServer.Stop();

    // _echoServer declaration
    private ITcpServer _echoServer;
`

Full example listed in TestEchoTcpServer in project MossbauerLab.SimpleExtensions.Tests