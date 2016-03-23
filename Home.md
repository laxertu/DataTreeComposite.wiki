An example of use:


    # My system. Let's imagine a book catalog
    class MySystemBook
    {
        public $title;
        public $author;
        public $ISBN;
        public function __construct($title, $author, $isbn)
        {
            $this->title  = $title;
            $this->author = $author;
            $this->ISBN   = $isbn;
        }
    }
    
    
    class MySystemCatalogue
    {
        /** @var  MySystemBook[] */
        public $books;
        public function __construct($books)
        {
            $this->books = $books;
        }
    }
    
    # Let's add wrappers to data tree
    
    class BookXMLMessage extends Node
    {
    
        public function __construct(MySystemBook $book)
        {
            $this->setName('Book');
            $this->setAttributes(['isbn' => $book->ISBN]);
            $this->setChild(new MessageElement('title', $book->title), 0);
            $this->setChild(new MessageElement('author', $book->author), 1);
        }
    
    }
    
    
    class CatalogueXMLMessage extends NodeList
    {
    
        public function __construct(MySystemCatalogue $catalogue)
        {
            foreach ($catalogue->books as $i => $book)
            {
                $this->addTree(new BookXMLMessage($book));
            }
        }
    
    }
    
    # let's make a catalogue
    $q     = new MySystemBook('Q', 'Luther Blisset', '123');
    $bible = new MySystemBook('The Holy Bible', 'Various', '456');
    
    $mySystemCatalogue = new MySystemCatalogue([$q, $bible]);
    
    # XML generation
    $xmlCatalogue = new CatalogueXMLMessage($mySystemCatalogue);
    
    $formatter = new XMLFormatter();
    $xml = $formatter->buildContent($xmlCatalogue);
    
$xml contains (but in one single line)

       <CatalogueXMLMessage>
    	<Book isbn="123">
    		<title>Q</title>
    		<author>Luther Blisset</author>
    	</Book>
    	<Book isbn="456">
    		<title>The Holy Bible</title>
    		<author>Various</author>
    	</Book>
    </CatalogueXMLMessage>

Note that formatter defaults to class name when node name is not setted. That's useful when implementing XML protocols. You can define a class for each message or node that occurs several times in different messages. Defining a good public API for them allows you to easily write unit tests.

Let's take a look now to Json formatter:



    $formatter = new JsonFormatter();
    $json = $formatter->buildContent($xmlCatalogue);
    echo $json;

$json contains (in one single line):


    {"CatalogueXMLMessage":[
        {
            "Book":{
                "title":"Q",
                "author":"Luther Blisset"
            }
        },
        {
            "Book":{
                "title":"The Holy Bible",
                "author":"Various"
            }
        }
    ]}


Note that Json formatter currently do not give support to attributes. In the future attributes treatment will be added by setting some flag to it for modifying behaviour in cases of conflictive node / attribute names (I think)
