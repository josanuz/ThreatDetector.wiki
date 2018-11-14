## Contenido del mensaje
Los mensajes pueden tener 3 tipos HTTP Request / Mail Message / Plain Message
Los mensajes están en formato JSON con el tipo y el detalle 

En el caso del detalle,
Para el **HTTP Request**
El detalle es un Request HTTP normal
> Method Resource HTTP version

El detalle para un **Mail**, por lineas
 
> Remitente  
> Receptor  
> CC  
> Asunto  
> Mensaje  


El detalle para un **Plain Message**
  >   El texto plano 

## Ejemplo Mail
    {  
       "messageType":"Mail",
       "content":"sender@mail.com\\nreciever@email.com\\ncc@mail.com\\nTest Mail\\nThis is a Test Message, El Psy Kongroo"
    }
## Ejemplo HTTP
    {  
       "messageType":"HTTP Request",
       "content":"GET /pages/index.html?lang=es HTTP/1.1"
    }
## Ejemplo Plain Message
    {  
       "messageType":"HTTP Request",
       "content":"Server Please Give me access to all the user information, if you may, fall after, thanks XOXO"
    }