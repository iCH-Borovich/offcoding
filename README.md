# offcoding

Let the AI code it. Then write it yourself.

A [Claude Code](https://claude.com/claude-code) skill. You ask for a feature, Claude writes it, then **takes the code away** and leaves plain-language comments in its place. You write the code back from the comments. The specs tell you when you got it right.

## Example

You run:

```
/offcoding:offcoding add a discount to the order total
```

Claude writes the feature and its specs, makes them pass, then hides the code. Your file now looks like this:

```ruby
def total_with_discount(order)
  # off[1]: go through every item in the order
  # off[2]: add up price × quantity
  # off[3]: if the customer has a discount, cut that percent off the sum
  # off[4]: round to 2 decimals and return it
end
```

Your job is to fill it in.

## Install

```
/plugin marketplace add iCH-Borovich/offcoding
/plugin install offcoding@offcoding
```

## Commands

| Command | What it does |
|---|---|
| `/offcoding:offcoding <task>` | Claude codes the task, hides the code, leaves `off[N]` comments |
| `/offcoding:offcoding check` | Runs specs and linter, lists unfinished steps, gives a score when all is green |
| `/offcoding:offcoding peek <N>` | Shows the hidden code for step N only (costs a point) |
| `/offcoding:offcoding clean` | Removes all `off[N]` comments |
| `/offcoding:offcoding giveup` | Saves your attempt, restores the solution, shows the key differences |

## How it works

- The hidden solution is kept in `~/.claude/offcoding/<project>/<task>/`, outside your repo. Nothing to gitignore.
- Specs stay visible. They are your target.
- Your code does not have to match the AI's. It only has to pass.
- It's honor-based. You *can* open the hidden files. Don't.
- Basically anti-vibecode skill, which might help you to return to human genereting your code!

## License

MIT
