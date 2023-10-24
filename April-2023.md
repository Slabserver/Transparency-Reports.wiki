### Donation Breakdown
**Breakdown Between 5th Of March - 5th Of April:**

Costs/Donations |      $
---|---
Monthly Paypal Donations¹| $6.08
Monthly Patreon Donations¹| $56.25
Monthly Cryptocurrency Donations¹| $0
Total Donations (Month)| $62.33
Existing Rollover Donations| $290.51
---|---
Dedicated Server Cost²| -$85.44
---|---
**Remaining Donation Funds** ³   |  **$267.40**

---

### State of the Slab
**Current staff tasks being tracked as of 30th April 2023⁴:**

![State of the Slab April 2023](https://github.com/Slabserver/Transparency-Reports/blob/master/State-Of-The-Slab/2023/April.png?raw=true "State of the Slab April 2023")

**Here's a recap of the staff team actions throughout the last month:**

- We hosted an April Fools server event, parodying Fortnite’s Season 2 by overhauling the visuals of our many areas around spawn. We've also released a world download for the April Fools changes, which can be found here: [link!](https://drive.google.com/file/d/1sgVcn6oNWd_7rEhTjIE75CTDyZcIPdXP/view?usp=share_link)
- We updated all of our servers to 1.19.4. In doing so, we felt a great disturbance in the Force, as if millions of Slabber mods suddenly cried out in terror and were suddenly silenced.
- We fixed advancement messages made in the survival and resource world not displaying in the other server (hopefully for the last time!) thanks to relying on the Paper API instead of packet listening, which can change between versions.
- We’ve spent several months monitoring some unexpected costs with our Backblaze and Restic backup system. This turned out to be from pruning the restic backups each day, causing much of the backup cache data to be redownloaded from Backblaze. We’re continuing to monitor what the best balance of backup history versus avoiding excessive pruning costs is.
- We migrated our kanban board to GitHub Projects, after ZenHub decided to try and charge a lot of money. Our State of the Slab screenshots will look a little different, but the new board is a little simpler, a little cleaner, and now integrated in the main Slabserver organization on GitHub. We’re _so_ professional.

---

### Server Donation Links
Paypal: http://paypal.slabserver.org/

Patreon: https://patreon.slabserver.org/

Ethereum Address⁵: `0xC55654f781fbea1A820ab9Ea731E16f27206A00b`

Nano Address ⁵ ⁶: `nano_1ga5xm9sqmaijgsnqti9atty7111a7gbdknram46pbpaecgfzrxbk4833e9w`

---

¹ Donation amount listed is after transaction fees have taken place.

² The dedicated server hosts all of our game servers, databases, as well as our various Discord bots. You can find more detail on this [in our wiki](https://github.com/Slabserver/Slabserver-Documentation/wiki/Architecture).

³ Unless disclosed otherwise, this will always be put forward towards next months server costs, and will be displayed in ‘rollover donations’ within the transparency report.

⁴ There will be occasions that certain items on the board are redacted, should they contain sensitive tasks or information.

⁵ This address will only ever be used for community purposes. Any transactions you see on a blockchain explorer reflect community donations moving to the address, or being sent to an exchange to be converted into fiat money to make donations with. Any conversion from crypto into fiat will be noted in the donation breakdown. The cryptocurrencies accepted by Slabserver are not to be considered financial or investment advice.

⁶ [Nano](https://nano.org/) is an interesting cryptocurrency I stumbled upon with some really promising green tech. While I don’t expect this address to be used, I believe that Nano allows us to receive the maximum % of your donation out of all available options, given that Paypal and Patreon seem to take an ever increasing cut.