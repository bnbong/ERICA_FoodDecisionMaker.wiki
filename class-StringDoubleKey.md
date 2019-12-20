id_str_restname : 음식점의 이름                                                 
id_str_menukinds : 음식점에서 파는 음식의 종류 (한식/양식)                                    
expensive : 가격 (쌈/비쌈)                                             
distance : 거리 (멀다/멀지 않다)                                               
rating : 평점 (높다/낮다)                                          

#사용된 메소드

***String 형***                                                                     
                                       
getKindString() : return id_str_menukinds 음식 종류를 리턴.                               
getNameString() : return id_str_restname 음식점 이름을 리턴.                                     
getExpensive() : return expensive 가격을 리턴.                                      
getDistance() : return distance 거리를 리턴.                                       
getRating() : return rating 평점을 리턴.                                     
toString() : 음식점 이름, 음식 종류, 가격, 거리, 평점을 String형식으로 리턴.                              

***boolean 형***                         

equals(Key m) : 인수로 받은 Key class m 과 비교하여 모든 요소가 같은지 판별.                      
equals_with_menu(Key m) : 인수로 받은 Key class m 과 id_str_menukinds 가 일치한지 판별.                            
equals_with_expensive(Key m) : 인수로 받은 Key class m 과 expensive 가 일치한지 판별.                               
equals_with_distance(Key m) : 인수로 받은 Key class m 과 distance 가 일치한지 판별.                           
equals_with_rating(Key m) : 인수로 받은 Key class m 과 rating 이 일치한지 판별.                      

