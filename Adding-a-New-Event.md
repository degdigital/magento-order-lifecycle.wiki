#Steps For Adding a New Event
##Create observer function
    public function newEventNameLifecyceEvent($event){
        $object = new Varien_Object();
        $object->setMessage('Something Here');
        $object->setPieceOfInformation('info');
        $this->_dispatchEvent('lifecycle_event', $object);
    }
##Register the observer is the config.xml
    <new_event_name>
       <observers>
           <new_event_name_lifecycle_event>
               <class>class/alias</class>
               <method>newEventNameLifecyceEvent</method>
           </new_event_name_lifecycle_event>
       </observers>
    </new_event_name>    