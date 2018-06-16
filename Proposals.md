# Voting

* Not voting / Abstaining, will not be counted.
* Pools vote on behalf of their miners.
* Miners may vote by appending their config files with:
    ```
    vote_yes=
    vote_no=
    ```
* You may vote for or against proposals such as:
    ```
    vote_yes=1,2,3
    vote_no=4
    ```

# Proposals
| ID | Proposal | Condition | Block Determined |
|-|-|-|-|
| 1 | [[SIP1-Fix-Block-Reward-Halving-Time]] | 1000 blocks, \>25% voting and \>50% agreement ||