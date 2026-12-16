# Allocation Comparison Cases

The examples below use hypothetical rules. Before applying them to another game, confirm the allocation unit and whether splitting is legal.

Items at the same tier receive integer supply in proportion to demand: take the integer parts first, then hand out the rest one unit at a time by fractional remainder, largest first. A separate design requirement says that when grouping changes, the same set of members should receive the same total supply.

## Controlled Comparison

Supply is fixed at 5. A has two members needing 1 each; B needs 5. Both runs start from the same state, with no other costs, priority differences, or bottlenecks. Only A's grouping changes.

| Grouping | Demand | Exact share | Integer part | After remainders | A total |
| --- | --- | --- | --- | --- | --- |
| Merged | 2, 5 | 10/7, 25/7 | 1, 3 | 1, 4 | 1 |
| Split | 1, 1, 5 | 5/7, 5/7, 25/7 | 0, 0, 3 | 1, 1, 3 | 2 |

Both runs use all 5 units, so conservation passes. After the split, both members have a remainder of 5/7, higher than B's 4/7, and two units remain to hand out, so the tie-breaking order does not affect the result. If "grouping does not affect supply" is a confirmed requirement, this case fails. If it is only a draft goal, report a design concern.

## Undefined Tie-Breaking

Supply is 1, and two demands are 1 each. The total allocation can be confirmed as 1, but without a rule for breaking equal remainders, which item receives the supply cannot be determined. Report these two conditions separately.
