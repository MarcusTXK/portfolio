{
"title":"ReCloset — Global Top 100 at the 2023 Google Solution Challenge",
"link":"https://github.com/reCloset/reCloset",
"date": "2023-06-01",
"image":"/img/recloset-cover.png",
"description":"Built the clothing exchange workflow for ReCloset, a Flutter and Firebase app selected for the global top 100. Firestore and Google Cloud Functions record trades confirmed through the app.",
"desciptionImage":"/img/recloset-cover.png",
"tags":[
"Flutter",
"Firebase",
"NodeJS",
"TensorFlow"
],
"featured":true
}

ReCloset was selected for the global top 100 in the 2023 Google Solution Challenge. Our team built a Flutter app for people to give away or trade secondhand clothing. Users could browse nearby listings, chat with an owner and arrange an exchange.

I implemented the trading workflow. Users could initiate and confirm trades in chat, then generate a QR code for the meetup. I used Google Cloud Functions to handle writes to Firestore when an exchange was confirmed. The [project repository](https://github.com/reCloset/reCloset) includes the code and demo.

### Product demonstration

{{< youtube X6tU68o3URM >}}
