# LotKeeper

A customer walks onto your lot ready to buy, and the car they want isn't there.
Now you're asking them to wait weeks while it's ordered and shipped — and plenty
of them won't. They'll drive to the dealer down the road who has it on the lot
today. That's not a waiting list, that's a lost sale. (And no, this isn't a
COVID-era story — it still happens now.)

I used to be a supervisor in a chain of airport stores, and one of my jobs was
making sure nothing on the shelves ever ran out. So I know this pressure from
the inside: ordering ahead, second-guessing how fast things sell, how long
delivery takes, how much to hold back — and carrying the quiet stress of not
wanting a single shelf to go empty. It's a lot to keep in your head, all day,
every day. That's exactly the weight LotKeeper is built to take off you. Same
forecasting I did by hand — bigger price tags, and now something doing the
heavy lifting with you.

## What it does

LotKeeper looks at what's on the lot, what's been selling, and how long orders
take to arrive, then tells the dealer what to reorder and how much — so the car
is already there when the buyer walks in.

It only suggests. The dealer decides. If something's odd — a colour nobody buys
— it flags it for a human instead of quietly ordering ten more.

## Run

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py
```