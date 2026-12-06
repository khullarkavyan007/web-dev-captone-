# Suggested MongoDB collections
User(name,email,passwordHash,role,profile)
Destination(name,description,images,category,bestSeason)
Package(providerId,destinationId,title,inclusions,price,capacity,status,images)
Trip(userId,title,startDate,endDate,travellers,destinationId,status)
ItineraryItem(tripId,dayNumber,title,location,notes,time,order)
Booking(userId,packageId,dates,travellers,total,status,paymentStatus,bookingRef)
Review(userId,packageId,rating,comment)

Implementation order: Express app -> MongoDB connection -> User/auth -> auth middleware -> destination CRUD -> package CRUD -> trip/itinerary CRUD -> booking workflow -> reviews -> admin/provider stats -> validation/error middleware -> frontend API integration -> Postman tests.
