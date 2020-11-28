A few examples that might give you a general sense of how it works:

**Getting the Vote User ID from the Vote**

```
VoteData voteData = event.getVote();
System.out.println("User ID is "+voteData.getUserID());
System.out.prinln("User voted for Bot ID "+voteData.getBotID());
System.out.println("Vote type was "+voteData.getType());

System.out.println(voteData.isWeekend() ? "It is Vote Weekend! This User gets double Rewards!! :cheer:" : "Not vote weekend, normal vote rewards :(");
```

**[Javacord](https://github.com/Javacord/Javacord) Example**
```
// Private-Messaging the Vote User after their successful Vote
VoteData vote = event.getVote();

User user = Main.api.getUserById(vote.getUserID()).join();
user.sendMessage("Thank you so much for voting "+user.getMentionTag()+"! Here's your Reward!!");
```