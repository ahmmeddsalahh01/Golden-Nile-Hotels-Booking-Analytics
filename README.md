# Golden Nile Hotels Booking Analytics Dashboard

## Overview
An interactive Power BI dashboard that analyzes the booking performance of Golden Nile Hotels, a hotel group with 8 hotels across 8 Egyptian cities. It covers revenue and performance, cancellations and no-shows, booking channels and payments, guest profiles, and booking behavior. The goal is to show where the group earns and loses revenue and which actions would improve occupancy value and reduce lost bookings.



## Business Questions
1. How much revenue does the group generate, and how does it change month to month?
2. How much revenue is lost to cancellations and no-shows, and when do they happen most?
3. Does booking lead time affect the cancellation rate?
4. Which hotels, cities, and room types drive revenue, and how well does each hotel use its rooms?
5. Which booking channels and payment methods perform best?
6. Who are the most valuable guests, and how much do loyalty tiers and guest countries contribute?
7. How long do guests stay, how far ahead do they book, and when do they check in?

## Data
- Source: Hotel booking dataset for Golden Nile Hotels (fictional hotel group)
- Period: bookings made during 2023, with check-ins from January 2023 to February 2024
- Scale: 9,000 bookings, 400 unique guests, 8 hotels in 8 cities, 5 room types
- Booking channels: Direct, Phone, Walk-in, Online Travel Agency
- Payment methods: Credit Card, Cash, Bank Transfer, Mobile Wallet
- Data model: star schema with a fact table (fact_bookings) connected to the dimension tables dim_hotel, dim_room_type, and dim_guest
- Measures Table: Total Bookings, Bookings Made, Realized Bookings, Realized Revenue, Realized Guests, Average Booking Value, Avg Booking Value (Realized), Average revenue per night, Revenue per available room, Cancellation Rate, Cancelled Bookings, No-show Rate, No-show Bookings, Avg Lead Time, Median Lead Time, Avg Length of Stay, Avg Spend per Guest, Check-ins, Bookings % of Total, Payment Share %, Share of Country Bookings, and Month Rank

## Dashboard Pages

### 1. Landing Page
A cover page with the dashboard title and navigation buttons to the other pages.

![Landing Page](images/Landing_Page.png)

### 2. Home Page
KPI cards for Total Bookings, Revenue, Lost Revenue, and Average Booking Value, plus the monthly revenue trend.

![Home Page](images/Home_Page.png)

### 3. Revenue and Performance
Total revenue by hotel, room type, and city, and revenue per available room by hotel.

![Revenue and Performance](images/Revenue_and_performance_Page.png)

### 4. Cancellations and No-Shows
Cancellation rate and no-show rate cards, cancellation rate by month, by booking lead time, and by channel.

![Cancellations and No-Shows](images/Cancellations_and_no-shows_Page.png)

### 5. Channels and Payments
Revenue, average booking value, and cancellation rate by booking channel, and average booking value by payment method.

![Channels and Payments](images/Channels_and_payments_Page.png)

### 6. Guests
Total unique guests, top 10 guests by revenue, revenue by loyalty tier, guest country versus preferred hotel city, and average spend per guest by country.

![Guests](images/Guests_Page.png)

### 7. Booking Behavior
Average length of stay, median and average lead time, peak check-in months, check-ins by day of week, average stay per hotel, and lead time distribution.

![Booking Behavior](images/Booking_behavior_Page.png)

## Key Findings

### Overall performance
- The group handled 9,000 bookings and generated 2.67M in revenue, with an average booking value of 384.
- Lost revenue reached 515.91K, equal to about 19% of realized revenue.
- Monthly revenue swings by about 21%, from a low of 257K in February to a high of 310K in October. March (306K) and August (304K) are the other peak months, and May (273K) is the second weakest.

### Hotels, cities, and room types
- Nile View Grand (357K), Marina Bay Resort (356K), and Palm Oasis Hotel (350K) lead in revenue, and revenue is spread evenly across most cities (12% to 13.4% each).
- Golden Pyramid Hotel in Marsa Alam is the clear underperformer at 264K, about 23% below the average of the other seven hotels, and the city holds only 9.88% of revenue.
- Revenue per available room tells a different story: Desert Rose Inn leads at 3,348, more than double Sapphire Suites (1,455). Nile View Grand, the top hotel by revenue, ranks only 7th at 1,682, and Sapphire Suites, 4th by revenue, ranks last.
- Executive Suites generate 32.29% of revenue and Junior Suites 21.81%, so premium rooms bring in 54% of revenue. Standard Rooms contribute only 7.58%.

### Cancellations and no-shows
- The cancellation rate is 14.8% and the no-show rate is 7.7%, so about 22.5% of bookings never turn into a stay.
- Cancellations peak in February and September (16.0%) and are lowest in December (12.4%) and January (13.3%).
- Last-minute bookings (0 to 7 days) cancel the most (15.4%), followed by 8 to 30 days (14.8%) and 31 to 90 days (14.6%). The gap is small, so cancellations are a general behavior and not only a lead-time problem.
- Direct bookings have the highest cancellation rate (15.6%), ahead of Phone (14.7%), Walk-in (14.5%), and Online Travel Agency (14.5%).

### Channels and payments
- Online Travel Agency is the top revenue channel (691K), followed by Direct (646K), Walk-in (638K), and Phone (612K). OTA earns about 13% more than Phone.
- Average booking value is almost identical across channels (24.4% to 25.4% share each), so channel revenue differences come from booking volume and not ticket size.
- Mobile Wallet has the highest average booking value (391), about 3% above Cash and Credit Card (379 each). Bank Transfer sits at 383.

### Guests
- The group served 400 unique guests, with average spend of about 6K to 7K per guest.
- Revenue is not dependent on a few guests. The top 10 guests together bring in about 67K, roughly 2.5% of revenue, and the top guest (Emily Müller) spends 12K.
- Guests without a loyalty tier generate 41.3% of revenue, Silver 32.02%, Gold 15.78%, and Platinum 10.89%. Gold and Platinum together represent only 26.67% of revenue.
- Guests from the UK, Netherlands, UAE, and USA spend the most (about 7K each), while Egyptian guests spend the least (about 6K).
- Destination preferences are balanced. Every city attracts between 11.9% and 13.5% of guests, with Cairo the most preferred.

### Booking behavior
- The average stay is 3 nights, with Marina Bay Resort, Sapphire Suites, and Desert Rose Inn the longest (2.9 nights) and Blue Lagoon Hotel, Nile View Grand, and Golden Pyramid Hotel the shortest (2.7).
- The median lead time is 30 days and the average is 29.86 days. About 49% of bookings are made 31 to 90 days ahead.
- Check-ins stay steady between 553 and 644 per month from March to December 2023, peaking in October (644).
- Wednesday is the busiest check-in day (1,042) and Saturday the quietest (958), a gap of only about 8%.

## Recommendations
1. Reduce cancellations and no-shows with a tiered policy. Offer a discounted non-refundable rate, require deposits for peak months, and send automated reminders 7 days and 48 hours before arrival. Focus first on the Direct channel (15.6%), short lead-time bookings (15.4%), and February and September (16.0%).
2. Build an overbooking and recovery strategy. With about 22.5% of bookings failing to materialize, calibrate controlled overbooking per hotel and month, and resell cancelled nights through last-minute offers to recover part of the 515.91K in lost revenue.
3. Launch a turnaround plan for Golden Pyramid Hotel. Review pricing, marketing, and channel mix for Marsa Alam against stronger hotels, since it is about 23% below the rest of the group.
4. Manage inventory by revenue per available room, not revenue alone. Nile View Grand and Sapphire Suites earn well but use rooms inefficiently (1,682 and 1,455). Apply dynamic pricing, room upgrades, and packages there, and replicate the Desert Rose Inn model (3,348) across the group.
5. Shift the room mix toward premium rooms. Executive and Junior Suites bring in 54% of revenue, so use upgrade offers and packages to move guests out of Standard Rooms (7.58%).
6. Invest in the Online Travel Agency channel while protecting direct margins. OTA leads revenue (691K) with the lowest cancellation rate, while Direct cancels the most. Offer Direct guests exclusive benefits tied to a non-refundable rate, and move Phone bookings toward digital booking.
7. Grow the loyalty program. Guests without a tier produce 41.3% of revenue, while Gold and Platinum produce only 26.67%. Enroll guests at booking and check-in, and use tier benefits to drive repeat stays. The top 10 guests (about 2.5% of revenue) show demand is broad, so a program aimed at the whole base can scale.
8. Smooth seasonality. Run packages, early-bird offers, and promotions in the weakest months (February at 257K, May at 273K), and raise rates in the peak months (March, August, and October). Add weekend packages to lift Saturday and Sunday check-ins, which are the lowest of the week.
9. Target high-value markets. Prioritize marketing to the UK, Netherlands, UAE, and USA, where guests spend about 7K, and build local packages for Egyptian guests, who spend the least. Promote Mobile Wallet payments with small incentives, since they carry the highest booking value (391).
10. Use booking lead time for pricing. Since about 49% of bookings come 31 to 90 days ahead, use early-bird pricing for that window and dynamic pricing for last-minute bookings (0 to 7 days), where cancellations are highest.

## Tools Used
- Power BI (data modeling, DAX measures, interactive dashboard design)
- Power Query (data cleaning and transformation)
- Excel (source data)
