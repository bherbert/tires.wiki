## Welcome to the tires wiki!

I discovered Brett Terpstra's "doing" script and thought it might scratch a personal itch; that of keeping tabs on what I'm "doing" regarding the tires going on/off my motorcycle.

So, I cloned the **doing** repo and created **tires**.

The goal is to have an inventory of individual tires, each described by: [brand, purchase-date, UID].  Then, the DSL would allow me to record events against this inventory:

To record the mounting of a particular set of tires:

    > tires on front UID1-front
    > tires on rear UID2-rear

Internally, doing those **on** events would do an automatic corresponding **off** event against the tires that are currently mounted (calculated by scanning the event log for the most-recent **on** event for the specified wheel).

The event log (internal database) would contain a time-ordered list of **on** and **off** events.

    > 2015-04-10, 9:48 AM: ON front UID1-front
    > 2015-04-10, 9:48 AM: ON rear UID1-rear  
    > 2015-04-10, 9:48 AM: OFF front UID1-front
    > 2015-05-10, 5:00 PM: ON front UID2-front
    > 2015-05-10, 5:00 PM: OFF rear UID1-rear 
    > 2015-05-10, 5:01 PM: OFF front UID1-front
    > 2015-05-10, 5:01 PM: ON rear UID2-rear 

