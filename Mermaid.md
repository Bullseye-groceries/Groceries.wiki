`

 classDiagram
      Payment "*" *-- "1" Product : payments
      User "1" -- "*" Receipt
      Receipt "1" -- "*" Payment
      class User{
       <<Identifiable>>
       <<Hashable>>      
          +UUID id
          +String image
          +String name
          +String cpf
          +String score
          +String team
      }

      class Receipt{
       <<Identifiable>>
       <<Hashable>>      
          +UUID id
          +String merchant
          +Date paidAt
          +Double total
          +Bool imported
      }

      class Payment{
       <<Identifiable>>
       <<Hashable>>
          +UUID id
          +String merchant
          +Double price
          +Double units
          +Date paidAt
      }


      class Product{
        <<Identifiable>>
        <<Hashable>>
          +UUID id
          +String description
          +String image
          +String ean
          +Double suggestedPrice
      }




`