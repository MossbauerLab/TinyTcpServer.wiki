It is possible to easily (with couple of code lines) create a simple Time server:

`

    XmlConfigurator.Configure();
    _logger = LogManager.GetLogger(typeof(TestTcpServer));
    _timeServer = new TimeTcpServer(LocalHost, TimeServerPort, _logger, true);
    _timeServer.Start();

    // when server finished, we must stop it
    _timeServer.Stop();

    // _timeServer declaration
    private ITcpServer _timeServer;
`
`

Full example listed in TestEchoTcpServer in project MossbauerLab.SimpleExtensions.Tests
