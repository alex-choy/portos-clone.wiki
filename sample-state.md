```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "babbler",
        previousOrderIds: [10, 32]
      },
      4: {
        id: 4,
        username: "kindlegem",
        previousOrderIds: []                        
      }  
    },
    foodItems: {
      1: {
        id: 1,
        name: 'guava cheese roll',
        price: '2.50',
        description: 'Pastry filled with guava jam and cheese'
        image_url: 'd8kwlkejeiasje.png'
      },
      2: {
        id: 2,
        name: 'potato ball',
        price: '1.50',
        description: 'Fried mashed potato ball, stuffed with ground meat',
        image_url: 'lk83612lkajdsfie.png'
      },
      3: {
        id: 3,
        name: 'almond croissant',
        price: '3.00',
        description: 'Croissant filled with an almond and sugar mixture, with powdered sugar and almonds',
        image_url: 'oie232mlkasidfj81.png'
      }
    },
    shoppingCartItems: {
      1: {
        id: 1,
        name: 'guava cheese roll',
        quantity: 3
      },
      2: {
        id: 2,
        name: 'potato ball',
        quantity: 4
      },
      3: {
        id: 8,
        name: 'dulce de leche besito cookie',
        quantity: 12
      },
    }, 
    orders: {
      10: {
        id: 10,
        foodItemIds: [1, 3, 4, 5]
      },
      32: {
        id: 32,
        foodItemIds: [9, 14, 25]
      }
    },
    displayedFoodItems: {
      5: {
        id: 5,
        quantity: 25
      }, 
      9: {
        id: 9,
        quantity: 200
      }
    }
  },
  ui: {
    
  }, 
  errors: {
    login: ["Incorrect username/password"],
    buyItemsForm: ["This item is out of stock"],
    
  },
  session: {
    currentUserId: 4,
    shoppingCartId: 58
      
  }
}
```