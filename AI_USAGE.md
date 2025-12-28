# AI Usage

Briefly describe how you used AI (tools, prompts, code snippets, fixes). Be concise and honest (using AI is fine; it's just a tool; we want to know your method). If you did not use AI, state that here.

First - some background.
I've started studying at TalTech's "IT Systems Development" Bachelor's program this year
mainly for my own interest in programming, possibly with the end goal of working in IT as a developer.
Now I'm finishing my first semester and therefore,
I've acually not had any experience with Java yet, let alone with a full stack application.

So, how have I used AI in this assignment:

First steps - I've had my good old friend ChatGPT (and Google, Java documentation, GeeksForGeeks, TalTech's Javadoc etc.)
help me with figuring out the inner workings of this program (which, I'll bet that when you ask me during an interview, 
I might still answer a bit hazily).
So mostly copied some snippets with prompts like "Explain this to me please.", and
"Why is this here?" and "Why does this do what I think it does?" and so on, so forth.

Then, after studying the assignment and thinking about it for a whole day or something, I've started to actually write
something down in the codebase. As is said in the assignment - the juice is in the backend. Therefore after some analyzing,
the assignment itself didn't actually look that terrifying.

So, as this is mostly AI Usage readme and not googling and reading up on documentation, I've also asked it to verify
my code syntax to me and help me along with that, spotting errors in that, by using prompts such as "Is this a clean way 
to implement the following logic?".

Quick note - returnBook failed for me as it did for some in the Discord channel.
As I understand, the UI side won't be checked anyway, however, I wanted to also do manual testing by using the UI,
so I decided to also change the UI in the app.component.ts and library.service.ts for returnBook.

For the assignment of optimizing canMemberBorrow, I tried to do it using a for-loop (modified from the original). then figured that with this example
it might work fine (and did), but what if there are 10000 books? So I prompted Gemini to help me (I use GPT or Gemini usually) with
a prompt along the lines of: "Is there a way to do this by using less resource?".
It told me there's a way to return canMemberBorrow with a single line which doesn't cycle through all books.
So I updated BookRepository, found that IntelliJ doesn't like something in BookRepositoryAdapter. Added a method there,
then also saw that it's still not okay, so I also went and added the countByLoanedTo to the JpaBookRepository.
Digging through it seemed to clear it up. I also asked Gemini to explain @Override to me in plain English first.
Considering that I'd done this, I also used the AI-s suggestion of adding indexes for "loaned to" to the Book.java table of books.
This was suggested to speed up the canMemberBorrow method for when there are a lot of books, so it can use indexes to search through them
instead of scanning through the whole list of books. Before AI suggested it to me, I didn't know about this due to my
lack of experience with databases and well, Java and Spring Boot in general.

Also about the dangers of AI and blind faith - I had an "argument" with Gemini as well. When I was finished with my backend modifications,
I copied the code to it with the assignment and asked for quick verification or if I'd missed anything. It said that it's alright, but
"what if there's a situation such as...". I quickly said that my code already works that way and it said "oh yes you are right, but
what if...?". I then once again said that it works exactly as intended and I've also verified the same exact situation with the UI.
To which it responded "oh yes you are correct". So I've learned to always take AI answers with a grain of salt whether it be in programming
or in my current field of structural engineering.

All in all, I had good use of AI for this assignment. If there was no AI, I think I would have still been able to figure it out, however
using AI makes it faster by it doing a lot of the searching and googling work for the user. I am also a believer that using AI without
any previous knowledge in the context of what you are doing makes it also a dangerous tool. This is due to being unable to even vaguely
assess if the answers you are given are logical and okay to use or not.

AI helped me verify what I have done and speed things up for researching content new to me.

# Assumptions
When first member in the queue is at max loans, meaning ineligible, they are then removed from the queue.
This is what I understood by "Returning a book must hand it to the next eligible reserver in order; skip ineligible/missing members and continue. Surface who received it."
