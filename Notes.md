General Idea: Hipster themed vinyl store
* Named the "Vynl store"
* Categories
  1. Services
    * Minor Idea: Offer a service to convert a CD to vinyl
    * Minor Idea: Vynl mix tape. Upload your MP3s and we will make a vinyl of them
  2. Records
  3. Equipment
* Models
  * Product
    * Name
    * Rating? (Calculated getter)
    * Price
    * Description
    * Primary Category
    * Sub Category
    * Weight // Moved weight field to Equipment Model
  * Service
    * ProductId
    * Processing Time
  * Record
    * ProductId
    * Artist
    * Release Date
    * Other Metadata to add later
    * Genres (CSV)
  * Equipment
    * ProductId
    * Weight 
  * Reviews
    * UserId
    * Rating
    * Comment
    * Approved?
  * User
    * username
    * isAdmin
    * hash
    * email
    * facebookId
    * googleId
  * Address
    * userId (Optional)
    * Name
    * Street1
    * Street2
    * City
    * State
    * Zip
  * Purchase // changed to Order
    * AddressId
    * Status
  * PurchaseItem // changed to orderItem
    * PurchaseId
    * ProductId
    * Quantity
* localstorage or cookies for for the cart
* Global state -> Redux
* Local state -> Local State

* Workflow
Static => Backend => Interactivity

https://awwapp.com/b/u0qerws8l/