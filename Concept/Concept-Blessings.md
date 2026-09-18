# Blessings

The player is offered three blessings from a randomly chosen god. The chosen god can be manipulated through the building of towers. Building towers tagged with e.g "Projectile", will improve the odds that a god also tagged with "Projectile" is picked. Likewise building towers for e.g Artemis, will increase the odds that she gets picked.

Continuing with Projectile and Artemis as the example, it would function as follows. Lets also assume the Greek Pantheon was selected at the start of the run.

- All gods start with some amount of tokens in the pool.
- All Greek gods gain some amount of tokens in the pool, from the selected Pantheon.
- As Artemis, Apollo and others are tagged with "Projectile", they get more tokens in the pool, for each tower tagged with "Projectile".
- For each tower with "of Artemis", Artemis gets more tokens in the pool.
- Say the resulting pool is 300 tokens, then each number from 1-300 corresponds to a token, associated with a god.
- A number is then randomly picked between one and however many tokens exist.
- The associated god of the selected token, is the one to offer a *Blessing*.

With this setup, the odds that you get blessing for a god relevant to the towers you already have some of is increased, but not guaranteed. It not being guaranteed, is where you then will need to adapt your plan to get the most out of acquired  *Blessings*.

Not all blessings are available from the get-go, some requires to be unlocked through the Skill tree or through Archivements.

***Developer Note:***
Could be implemented as a one wheeled 'Slot Machine', with the sizes of each slot corresponding to how many tokens the god in that slot has. While spinning, it could show the god of the slot currently being pointed at to the side.
The player should at all times be able to bring up a view showing how many "Tokens" each god has at the current moment.

## Temple Condition

The condition of the Temple can affect the gods' willingness to provide
Blessings.

Allowing the Temple to take significant damage may reduce the weighting of
some gods in the token pool. Individual Blessings may also have a minimum
Temple Health requirement and therefore be unavailable while the Temple is
too damaged.

Gods do not necessarily react equally to Temple damage. Their reactions can
depend on the individual god and their theme.

Repairing the Temple can therefore be useful not only for preventing defeat,
but also for restoring access to gods and Blessings.
