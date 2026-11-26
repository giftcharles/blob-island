# Blob Island

A single-page web demo of Fisher's principle: why animals are born about half male.
Blobs on a low-poly island carry one heritable "sun chance", the odds a baby is a son. Selection pushes it toward 50%.

Rules (rebuilt from the 8 Minute Analysis video "Why Aren't There Way More Women Than Men?", not the creator's code):
- Every female has one baby a season. The father is a random eligible male.
- A baby is a son with probability equal to the average of its parents' sun chances. It inherits one parent's sun chance, plus a mutation.
- Nobody dies of old age. With limited food, the island keeps a random sample of adults and babies together.

Scenarios: every mother the same, mothers can differ, starting from the other end, no food limit,
half of sons die young, only the top 10% of males father. Sliders control starting sun chance, mutation,
food capacity, son survival, fathering share and speed. Charts show population (log scale), share of sons and babies each season.

Open `index.html` in a browser. No build step.
