# Steps For Adding a New Event
1. Create observer function
    public function newEventNameLifecyceEvent($event){
       $object = new Varien_Object();
       $object->setMessage('Something Here');
       $object->setPieceOfInformation('info');
       $this->_dispatchEvent('lifecycle_event', $object);
    }
2. Register the observer is the config.xml

