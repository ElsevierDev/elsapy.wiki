At the basis of the elsapy module lies the ElsClient class. This class establishes the interface through which [objects in the document/author/affiliation model](https://github.com/ElsevierDev/elsapy/wiki/Understanding-the-data) communicate with api.elsevier.com to get their data. Whatever your program is supposed to do, you probably want to start it with instantiating that interface:

    myCl = ElsClient('[my_api_key]')

In this, \[my_api_key\] is the APIkey that you received when you registered your application on <https://dev.elsevier.com>.

Alternatively, you can leverage the config.json provided with elsapy to store your apikey in a configuration file, and have your program read it from there:

    ## Load configuration
    conFile = open("config.json")
    config = json.load(conFile)
    conFile.close()
    
    ## Initialize client
    myCl = ElsClient(config['apikey'])
    myCl.inst_token = config['insttoken']

Once you have established the client interface, you can use it in your calls to various objects when you tell them to 'read' their own data, e.g.:

    myAuth.readDocs(myCl)