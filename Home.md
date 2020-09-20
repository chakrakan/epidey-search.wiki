Welcome to the epidey-search wiki!

## Overview

“The current problem with search engines is that they personalize the results based on your past history,”

“As researchers, you can fall into basically this rabbit hole that puts you in an echo chamber where you're essentially confirming your previous search history.” 

“To overcome that, we need to not treat researchers and clinicians like consumers, but instead, the search must treat them as what they are: researchers looking for new things.”

## References & Resources Used

#### Document & Chunk

In Jina, a Document is anything that you want to search for: a text document, a short tweet, a code snippet an image, a video/audio clip, GPS traces of a day. A Document is also the input query when searching.

Therefore, for our purposes - a Document would be the text based research papers, while the search query itself would be a text based topic.

Q: How do you differentiate between document being the entire paper vs the query just being some text to search within the paper?

A Chunk is a small semantic unit of a Document. It could be a sentence, a 64x64 image patch, a 3 second video shot, a pair of coordinate and address.

So chunks would be sentences within the research paper. Query's would be based on sentiment analysis of the chunks and based on the overall sentiment of the document, 

#### Links 

- https://www.curiousily.com/posts/sentiment-analysis-with-bert-and-hugging-face-using-pytorch-and-python/
- https://towardsdatascience.com/use-cases-of-googles-universal-sentence-encoder-in-production-dd5aaab4fc15#:~:text=The%20Universal%20Sentence%20Encoder%20encodes,publicly%20available%20in%20Tensorflow%2Dhub.
- https://huggingface.co/transformers/pretrained_models.html
- https://www.nltk.org/index.html
- https://www.youtube.com/watch?v=AUOf9ZTViAY&t=381s&ab_channel=AngelHack
- https://github.com/jina-ai/jina-hub
- https://docs.jina.ai/index.html
- https://www.freecodecamp.org/news/how-to-think-about-your-data-in-a-different-way-b84306fc2e1d/
