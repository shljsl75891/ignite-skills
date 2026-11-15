# How machines understand meaning

Take two sentences:

```txt
I ate the apple in the afternoon.
```

```txt
Apple launched a new device
```

Which "apple" does each sentence mean? We know the answer at once. A machine does not. Token IDs have no meaning (previous lesson), so we need something more.

## Vectorisation and embeddings

Vectorisation turns information (text, images, documents) into vectors. A vector is an array of numbers. Machines can then do maths on it, such as measuring similarity.

![](/assets/2026-11-15-16-42-38.png)

These vectors are embeddings. An embedding model makes them, and each company has its own. Modern models use thousands of dimensions. They learn these from huge datasets. Think of all the data on the internet. Training on it teaches the model the meaning of the information.

> [!TIP]
> An embedding is a learned numerical representation of an item. It is not the true meaning of the item. It holds useful patterns and relationships with other items, in a form that machines use easily.

Humans do not write these patterns by hand. We train a model on cat and dog images. It learns what they share and how they differ. Nobody tells it what a cat is.

![](/assets/2026-11-15-17-24-36.png)

The same happens with "Monkey" and "Banana", "Dog" and "Bone", "Car" and "Road". The model learns these links from real data on the internet. Related items end up close together.

![](/assets/2026-11-15-17-51-28.png)

> [!NOTE]
> We can explore vectors with the [Embedding Projector](https://projector.tensorflow.org/).

### Dimensions

Each dimension holds one learned property. For a human, dimensions could be `height`, `weight`, `age` and `hair color`. Language is harder: one word has different meanings in different contexts. So embedding models need thousands of dimensions.

Large vectors cost more. They need more data and compute to train, and the maths on them is slow. More dimensions do not always mean better quality.

### Semantic similarity

Semantic similarity shows how close two texts are in meaning. "How do I center a div" and "How can I align an HTML element in the middle of its parent container" share almost no words. They mean the same. A keyword system fails here. An embedding model sees the link.

![](/assets/2026-11-15-18-11-22.png)

$$
\text{similarity}(A, B) = \cos(\theta) = \frac{A \cdot B}{\|A\| \, \|B\|}
$$

Cosine similarity compares the direction of two vectors, not their length. A value near 1 means similar. Near 0 means unrelated. Near -1 means opposite. It is only maths on numbers, yet it lets us compare meaning and not just identical words.

> [!CAUTION]
> Embeddings do not check facts, intent, quality or safety. "JavaScript is the best language" and "JavaScript is the worst language" are close together, but they say opposite things.

## Token and text embeddings

Anything can have an embedding: a token, word, sentence, document, image, audio clip or video. So we always ask: an embedding of what, and for which task?

| | Token embeddings | Text embeddings |
|---|---|---|
| Scope | One vector per token | One vector for the whole text |
| Used by | LLMs, inside, step by step | Search, RAG, clustering, recommendations, classification, duplicate detection |

A token embedding replaces the meaningless token ID with a dense vector. This is only the first representation. The model changes it as it reads the words around it.

> Text => Tokenization => Token IDs => Embeddings => Contextualized Embeddings

![](/assets/2026-12-12-16-10-09.png)

### Positional information

A token embedding says which token it is. The model also needs to know where the token is. "Dog bites man" and "Man bites dog" have the same tokens but opposite meanings. Models store order with special techniques, such as positional encodings.

> **Embedding** (which token) + **Position** (where in the context) = meaning of the sentence.

Natural language processing is hard. Hats off to the scientists and engineers in this field. It took years of research to get machines to this point. We are still far from perfect, but progress comes every day. It is an exciting time to work here.

## Static and contextual embeddings

1. I ate the Apple in the afternoon.
2. Apple launched a new device.

"Apple" is a fruit in the first sentence and a company in the second. A static embedding gives "Apple" one fixed vector in both. This fails at _polysemy_ (one word, many meanings). A contextual embedding reads the words around it and gives a different vector each time. "Ate" and "afternoon" point to the fruit. "Launched" and "device" point to the company.

### Glance at the transformer

![](/assets/2026-12-12-16-33-13.png)

The first token embedding for "Apple" is the same in both sentences. The tokens then pass through the transformer layers. Self-attention mixes in the nearby words. The two internal representations split apart because of _context_.

## Bias in embeddings

LLMs train on text that humans wrote, so they learn human bias. One person calls a public figure good. Another calls the same figure bad. Embeddings can keep such unwanted links, and no company wants them in its models.

## Keyword search and semantic search

![](/assets/2026-12-12-17-07-51.png)

Keyword search needs exact matches. "How do I centre a div?" misses a document about "CSS flexbox" and "align". Semantic search embeds the query and each document, compares the vectors, and returns the closest ones. No shared words are needed.

> [!TIP]
> Keyword search is still best for exact matches: product IDs, error codes, dates, places and legal clauses. Hybrid search uses both.

## Myths and truths

| Myth | Truth |
|---|---|
| An embedding is a dictionary of tokens | An embedding is a numerical representation of learned relationships |
| Each dimension has one clear human meaning | Meaning is spread across many dimensions |
| Similar embeddings mean identical meaning | They can show topic, association, opposition, category or shared context |
| Embedding similarity proves a statement is true | Similarity shows relatedness, not truth |
| One embedding model works equally well for every task | Results depend on language, domain, data type, text length and training goal |
| Visual clusters show the original space perfectly | 2D and 3D projections lose information |
| A larger embedding dimension is always better | Larger vectors cost more storage, time and money, and can change quality |

## Real-world applications

Embeddings turn information into numbers, so they fit many tasks:

1. **Recommendations**: suggest items close to what a user liked. Netflix, YouTube and Spotify do this.
2. **Clustering**: group similar items, such as customers with similar behaviour.
3. **RAG (retrieval-augmented generation)**: find the right chunks in a knowledge base for a question.
4. **Duplicate detection**: find similar documents, as in plagiarism checks.
5. **Classification**: label text by meaning, such as positive, negative or neutral.
6. **Multi-modal search**: put text, images and audio in one vector space. A text query can find images, and the reverse. The text "White cat" and a photo of a white cat point in a similar direction.
