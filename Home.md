Welcome to the waylostream wiki!


WayloStream earns better streaming rates for songs to artists by charging a per-stream fee to consumers. After creating an account and allowing the exchange of their email address, the consumer is provided with the right to listen to each song (1) time without cost as a preview. Subsequent listens will require the purchase of credits. The number of credits required per listen is set by the artist in an admin area.

The platform will require (3) main services:

Application
Artist Portal
Consumer Portal
User Data Storage
User File Storage
User payment method storage
HD Audio Storage
HD Audio Conversion
Payment Module to process incoming payments
Digital Bank to manage artist earnings and consumer wallets
Audio streaming HTML5 / JS 
Payout module to withdrawal artist’s funds
Money tracking and earnings reporting (taxes)

Account registration
Account verification
File uploads
Change file meta information
Change credit requirements for songs
Withdraw earned funds from streaming and tips
Download financial reports
View reporting for song consumption
Input advanced metadata for songs


Account Registration
Purchase credits page
Digital Wallet to show remaining credits
Discovery platform to find additional music
Purchase ownership of songs allowing unlimited lifetime streaming and downloads
Digital song library of owned material
Send tips to artist as purchased credits
Feedback comments module
Social media share module

Data

song
Data: Storage ID, display name, bitrate, length, filetype, cost_stream, cost_purchase
Relationships: project, album, people, studio, composer, engineer
Project 
(artist or band)
Data: Artist ID, Name, Location ID, websites, social network urls, bio, links
Relationships: Albums, Names, Locations, Songs, people, similar artists, project_bank
locations
Data: City, state or province, postal code, country
Relationships: 
people
Data: Name, instruments, birthday, birthplace, active location, gender, is_performer, is_engineer, is_composer
Relationships: Locations, artist or project
studios
Data: name
Relationships: location, people, 
streams
Data: stream_id, consumer ID, song:cost_stream, number_plays, first_access, last_access
Relationships: song, albums, project, consumer
transactions
Data: id, amount, song:cost_purchase, date
Relationships: project, consumer
consumer
Data: email, display_name, real_name, account_created, last_access, last_ip, 
Relationships: location, stored payment methods, consumer_wallet
consumer_wallet
Data: id, balance, last_transaction_obj (date, amount, song, project)
Relationships: project, consumer, transactions, streams,
project_bank
Data: id, balance, 
Relationships: project, transactions, streams, 





