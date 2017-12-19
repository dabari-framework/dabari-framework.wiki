
Text in dabari is in utf8 format , dabari with the help of utf8cpp library provide a way to process the text

simple usage:
    // setting text to show in widget
    // can be any language as long it is in utf8 and stored in std::string
    widget.SetText(" my awesome text ");

   // getting text
   const std::string& mytext =  widget.GetText();

   // to modify text without causing the hole widget text to be reprocessed by the renderer
   // use AlterText function , useful when dealing with very large text
   widget.AlterTextAdd(position,"my new text");
   widget.AlterTextRemove(position,number_of_bytes);
    
    
    