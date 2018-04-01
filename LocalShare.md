# search : 
   
   * interface:  
     
              http://localhost:8080/locationsshare/searchAround
   * method  

              post
   * parameter:

              horizontalRange: int       ok
              verticalRange : int        ok 
              currentlati:    double     ok 
              currentlong：    double     ok
              page:           int        nok
              count:          int        nok 
              user       :    string     nok

    * responds:
              
           {
              status:   int       
              msg:   string
              date: {
                       count : int
                       [obj,obj]             
              }
           }

             
             obj: {      
                   hits：   int             ok,
                   user:   string          ok,
                   userId:  long           ok,
                   lati:    double         ok,
                   long:    double         ok,
                   content:  string        ok
                   link:     string        ok
               }
 

                

# push : 
   
   * interface:  
     
              http://localhost:8080/locationsshare/push
   * method  

              post
   * parameter:

              currentlati:    double     ok 
              currentlong：    double     ok
              user       :    string     nok
              content    :    string     ok

    * responds:
              
           {
              status:   int       
              msg:   string
              date: null
           }

                



查询：
http://localhost:8080/locationsShare/search?repository=locationsshare&table=message&horizontalRange=100&verticalRange=100&currentLati=85&currentLong=85&user=qw&userId=01&page=1&count=10

添加：
http://localhost:8080/locationsShare/push?repository=locationsshare&table=message&currentLati=85&currentLong=85&user=qw&userId=01&content=wwwwwww