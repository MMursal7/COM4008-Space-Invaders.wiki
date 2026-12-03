# How I test

I made a file that I called test_barrier.py. what I did is use the (pytest) tool and the (py -3.12 -m pytest) command which I put into the terminal to test if the code is doing what its supposed to, and I used assert to check for the answers.

# The 10 tests

test_one_hit() It checks that the barrier gets hit only once and that there is 1 health point taken off the barrier.

test_last_hit() This checks that the barrier gets destroyed after it is hit 4 times.

test_hit_after_destroyed() This checks that the barrier that was destroyed health does not go below 0 and that the height stays 0 too.

test_hit_makes_barrier_shorter() This checks that each hit shrinks the barrier.

test_other_barrier_untouched() This checks that the damage done to one barrier has no effect with the other barriers.

test_bullets_from_top() This one only asks whether the bullet coming from the top is making contact with the barrier or is being detected by it, it does not shrink it

test_bullets_from_bottom() This checks if the bullet from below is damaging the barrier and also shrinking it.

test_bullets_from_far_away() This checks that bullets from far away do not touch the barrier.

test_bullets_destroyed() This checks that the bullet cannot hit a barrier that is already destroyed.

test_bullets_from_top_shrinks() This checks that the bullets from above damage and also shrink the barriers.

# Overall 
These tests make sure that the barriers when damaged they are done so correctly, and when destroyed its not able to be hit anymore and that the bullets are detected properly where and when they hit.

# From red to green

1. I failed this test because the barrier could still be hit after it was destroyed which made its health go down to minus 1. I stopped it by not allowing it to be damaged after health hits 0.

2. I failed another test because I used a name for a method that did not exist I used touches when I was supposed to be using connected.


# Outcome

The outcome is that in the end I got 10 passes all green.

<img width="293" height="85" alt="image" src="https://github.com/user-attachments/assets/0275083c-b8a1-4b56-be8c-2ac83ff1e707" />


# Not yet tested

What I have not tested yet is the bullets from my partner's side of the code and all the barriers at once.

