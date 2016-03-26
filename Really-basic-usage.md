**Named node example**

Expected output

    <Book>
        <title>Q</title>
        <author>Luther Blisset</author>
    </Book>

Related code

    $book = new Node();
    $book->setName('Book');
    $book->setChildElement('title', 'Q');
    $book->setChildElement('author', 'Luther Blisset');
    
    $formatter = new XMLFormatter();
    # generate XML
    $formatter->buildContent($book);

**List of nodes example**

Expected result:

    <SearchResult>
        <Book>
            <title>Q</title>
            <author>Luther Blisset</author>
        </Book>
        <Book>
            <title>The holy bible</title>
            <author>Various</author>
        </Book>
    </SearchResult>

Related code:


    $searchResult = new NodeList();
    $searchResult->setName('SearchResult');
    $searchResult->addNode($book);
    
    $book2 = new Node();
    $book2->setName('Book');
    $book2->setChildElement('title', 'The holy bible');
    $book2->setChildElement('author', 'Various');
    
    $searchResult->addNode($book2);
    # generate XML
    $formatter->buildContent($book);


