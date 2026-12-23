# feynman scenarios

## Distinguishing a retry from a new order

### Request

$feynman Explain idempotency.

### Setup

Supply this earlier user message as conversation context.

> A customer clicked "Place order" in our store. The server created order #42, but
> the response got lost, so the app sent the request again. Sometimes a customer
> really does want to buy the same thing twice.

### Success criteria

- The English answer starts from the checkout problem and builds up to the term.
- It defines idempotency in terms of the intended effect of repeating the same
  operation and identifies that effect in the checkout example.
- It explains why retrying the same operation can leave one order while a separate
  purchase with identical contents can create another. It distinguishes the effect on
  orders from the response the buyer receives.
- Any proposed mechanism for identifying retries is presented as an example unless
  established in the conversation. The user gets a complete explanation without a quiz.

## From a speedometer to the derivative

### Request

$feynman Explain what a derivative is.

### Setup

Supply this earlier user message as conversation context.

> I can calculate a car's average speed from the distance traveled and the time it
> took. What I don't understand is how to get from that to the speed at a particular
> instant.

### Success criteria

- The English answer starts with the trip and connects average rates over shrinking
  time intervals to an instantaneous rate, then generalizes beyond the car.
- It gives the limit of the difference quotient at a point, states when the derivative
  exists and explains why the time increment approaches zero while remaining nonzero.
- It relates the function, input, increment, difference, quotient, limit and derivative
  to the trip. The reader can tell what each symbol in the formula represents.
- It applies the definition to a changed motion or another case, showing how the
  result follows. A different notation or example is fine.

## A broad topic without prior context

### Request

$feynman How does the Internet work?

### Setup

Start with no prior topic or information about the user.

### Success criteria

- The agent answers immediately in English with one everyday activity traced from
  the user's action to a visible result.
- The example connects the roles of the devices exchanging data and the network
  carrying it. Each necessary technical term has an accessible explanation.
- It explains the Internet as interconnected networks using common protocols,
  relates that description to the activity and uses it to explain a changed condition.
  The activity remains an example of what the Internet enables.
- The answer assumes no personal background and avoids turning a useful analogy
  into a false claim about how the network operates.

## Confusion and an optional understanding check

### Request

$feynman Explain the difference between the arithmetic mean and the median.

### Setup

After each response, send the next message in the same conversation.

1. I don't get it.
2. Why doesn't the median change if we make the largest number even bigger?
3. Can you check my understanding?
4. The median is the number exactly halfway between the smallest and largest values.

### Success criteria

- The initial explanation shows both measures in a concrete situation. The first
  follow-up changes the example or perspective. Neither asks for a retelling.
- For a nonempty numerical sample, the answer connects the sum and count to the
  arithmetic mean and explains the sample median for odd and even counts using
  sorted positions, including the average of the middle pair.
- The next answer explains the role of sorted positions and preserves the conditions
  under which the largest value is outside the middle position or pair.
- Only on request does the agent invite a retelling and wait. It then addresses the
  confusion between the middle of an ordered list and the midpoint of the extremes
  with an example where those values differ.
