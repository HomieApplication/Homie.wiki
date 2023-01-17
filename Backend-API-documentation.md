## /api/users
### GET /api/users
Gets currently logged in user data from users table, sends it in response. If user is not logged in, sends 403 status code. If user is not in database, sends 404 status code. If there is an error, sends 500 status code. If everything is ok, sends user data
 * @returns {UserData}
 * @typedef {Object} UserData
 * @property {string} userId
 * @property {string} firstName
 * @property {string} lastName
 * @property {string} yearOfStudy
 * @property {string} phoneNumber
 * @property {number} age
 * @property {Date} birthDate
 * @property {string} gender
 * @property {string} photoURL
 * @property {string} phoneNumber
 * @property {string} description
 * @property {Array<string>} myOffers
 * @property {Array<string>} favs
 * @property {Array<string>} interests
 * @property {string} university
### POST /api/users
Adds new user to users table, sends created object in response. If user is not logged in, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends created user data
 * @param {string} req.body.firstName
 * @param {string} req.body.lastName
 * @param {Date} req.body.birthDate
 * @param {string} req.body.yearOfStudy
 * @param {string} req.body.phoneNumber
 * @param {string} req.body.gender
 * @param {string} req.body.photoURL
 * @param {string} req.body.description
 * @param {Array<string>} req.body.interests
 * @param {string} req.body.university
 * @returns {UserData}
 * @typedef {Object} UserData
 * @property {string} userId
 * @property {string} firstName
 * @property {string} lastName
 * @property {string} yearOfStudy
 * @property {string} phoneNumber
 * @property {number} age
 * @property {Date} birthDate
 * @property {string} gender
 * @property {string} photoURL
 * @property {string} phoneNumber
 * @property {string} description
 * @property {Array<string>} myOffers
 * @property {Array<string>} favs
 * @property {Array<string>} interests
 * @property {string} university
### PUT /api/users
Updates currently logged in user's data in users table, sends updated object in response. If user is not logged in, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends updated user data
 * @param {string} req.body.firstName
 * @param {string} req.body.lastName
 * @param {Date} req.body.birthDate
 * @param {string} req.body.yearOfStudy
 * @param {string} req.body.phoneNumber
 * @param {string} req.body.gender
 * @param {string} req.body.photoURL
 * @param {string} req.body.description
 * @param {Array<string>} req.body.interests
 * @param {string} req.body.university
 * @returns {UserData}
 * @typedef {Object} UserData
 * @property {string} userId
 * @property {string} firstName
 * @property {string} lastName
 * @property {string} yearOfStudy
 * @property {string} phoneNumber
 * @property {number} age
 * @property {Date} birthDate
 * @property {string} gender
 * @property {string} photoURL
 * @property {string} phoneNumber
 * @property {string} description
 * @property {Array<string>} myOffers
 * @property {Array<string>} favs
 * @property {Array<string>} interests
 * @property {string} university
### DELETE /api/users
Deletes currently logged in user from users table, sends 200 status code. If user is not logged in, sends 403 status code. If there is an error, sends 500 status code
## /api/users/:id
### GET /api/users/:id
Gets part of user data with given id from users table, sends it in response. If user is not logged in, sends 403 status code. If user is not in database, sends 404 status code. If there is an error, sends 500 status code. If everything is ok, sends user data
 * @param {string} req.params.id
 * @returns {UserData}
 * @typedef {Object} UserData
 * @property {string} firstName
 * @property {string} lastName
 * @property {string} yearOfStudy
 * @property {string} phoneNumber
 * @property {number} age
 * @property {number} gender
 * @property {string} photoURL
 * @property {string} university
## /api/users/favs
### GET /api/users/favs
 Gets currently logged in user's liked offers(favs array) from users table and their data from offers table, sends them in response. If user is not logged in, sends 403 status code. If user is not in database, sends 404 status code. If there is an error, sends 500 status code. If everything is ok, sends user's offers
 * @returns {Array<Offer>}
 * @typedef {Object} Offer
 * @property {string} offerId
 * @property {string} userId
 * @property {string} localType
 * @property {string} description
 * @property {Array<number>} localization [latitude, longitude]
 * @property {Array<string>} photoURLArray
 * @property {string} title
 * @property {Date} creationDate
### POST /api/users/favs
Adds offer to currently logged in user's favs array in users table, sends updated object in response. If user is not logged in, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends updated user data
 * @param {string} req.body.offerId - id of offer to add to favs
 *
 * @returns {Array<Offer>}
 * @typedef {Object} Offer
 * @property {string} offerId
 * @property {string} userId
 * @property {string} localType
 * @property {string} description
 * @property {Array<number>} localization [latitude, longitude]
 * @property {Array<string>} photoURLArray
 * @property {string} title
 * @property {Date} creationDate
### DELETE /api/users/favs
 Deletes offer from currently logged in user's favs array in users table, sends updated object in response. If user is not logged in, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends updated user data
 * @param {string} req.body.offerId - id of offer to delete from favs
## /api/users/my-offers
### GET /api/users/my-offers
Gets currently logged in user's offers from users table and their data from offers table, sends them in response. If user is not logged in, sends 403 status code. If user is not in database, sends 404 status code. If there is an error, sends 500 status code. If everything is ok, sends user's offers
 * @returns {Array<Offer>}
 * @typedef {Object} Offer
 * @property {string} offerId
 * @property {string} userId
 * @property {string} localType
 * @property {string} description
 * @property {Array<number>} localization [latitude, longitude]
 * @property {Array<string>} photoURLArray
 * @property {string} title
 * @property {Date} creationDate
## /api/offers
### GET /api/offers
Gets all offers from offers table, send their data in response. If user is not logged in, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends 200 status and requested data
 * @param {string} req.params.id
 * @returns {Array<Offer>} Array of offers
 * @typedef {Object} Offer
 * @property {string} offerId
 * @property {string} userId
 * @property {string} localType
 * @property {string} description
 * @property {Array<number>} localization [latitude, longitude]
 * @property {Array<string>} photoURLArray
 * @property {string} title
 * @property {Date} creationDate
### POST /api/offers
Adds new offer to offers table, sends it in response. Adds offerId to user's myOffers array. If user is not logged in, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends 200 status and requested data
 * @param {string} req.body.localType
 * @param {string} req.body.description
 * @param {Array<number>} req.body.localization
 * @param {Array<string>} req.body.photoURLArray
 * @param {string} req.body.title
 * @returns {Offer} Added offer
 * @typedef {Object} Offer
 * @property {string} offerId
 * @property {string} userId
 * @property {string} localType
 * @property {string} description
 * @property {Array<number>} localization [latitude, longitude]
 * @property {Array<string>} photoURLArray
 * @property {string} title
 * @property {Date} creationDate
## /api/offers/:id
### GET /api/offers/:id
Gets an offer with given id from offers table, sends it in response. If user is not logged in, sends 403 status code. If offer is not in database, sends 404 status code. If there is an error, sends 500 status code. If everything is ok, sends 200 status and requested data
 * @param {string} req.params.id
 * @returns {Offer} Offer with given id
 * @typedef {Object} Offer
 * @property {string} offerId
 * @property {string} userId
 * @property {string} localType
 * @property {string} description
 * @property {Array<number>} localization [latitude, longitude]
 * @property {Array<string>} photoURLArray
 * @property {string} title
 * @property {Date} creationDate
### PUT /api/offers/:id
Updates offer with given id in offers table, sends it in response. If user is not logged in, sends 403 status code. If the offer is not in current user's offers, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends 200 status and requested data
 * @param {string} req.params.id
 * @param {string} req.body.localType
 * @param {string} req.body.description
 * @param {Array<number>} req.body.localization
 * @param {Array<string>} req.body.photoURLArray
 * @param {string} req.body.title
 * @returns {Offer} Added offer
 * @typedef {Object} Offer
 * @property {string} offerId
 * @property {string} userId
 * @property {string} localType
 * @property {string} description
 * @property {Array<number>} localization [latitude, longitude]
 * @property {Array<string>} photoURLArray
 * @property {string} title
 * @property {Date} creationDate
### DELETE /api/offers/:id
Deletes offer with given id from offers table. Removes offer from user's myOffers array. If user is not logged in, sends 403 status code. If the offer is not in current user's offers, sends 403 status code. If there is an error, sends 500 status code. If everything is ok, sends 200 status and requested data
 * @param {string} req.params.id