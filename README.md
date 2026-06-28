# ChromaDB + LangChain Example

This project demonstrates how to create a simple vector database using Chroma and LangChain, then perform basic document operations such as adding, searching, updating, and deleting records.

## What this project does

The notebook stores a collection of actor-related documents in a Chroma vector database. Each document contains:

- a text description of an actor
- metadata such as name, title, active years, and source

These documents are embedded into vectors so they can be searched semantically.

## Main components

### 1. Imports
The notebook imports:

- `langchain_openai` and `langchain_ollama` for embeddings
- `langchain_community.vectorstores.Chroma` for the vector database
- `langchain_core.documents.Document` to create documents
- `dotenv.load_dotenv()` to load environment variables

### 2. Creating sample documents
A list of `Document` objects is created. Each one has:

- `page_content`: the actual text data
- `metadata`: extra information attached to the document

These represent Bollywood and South Indian film actors.

### 3. Embedding model
The notebook uses:

```python
embeddings = OllamaEmbeddings(model="nomic-embed-text")
```

This converts text into numerical vector representations that Chroma can store and search.

### 4. Creating the Chroma database
The vector store is created with:

```python
vector_store = Chroma(
    embedding_function=embeddings,
    persist_directory='chroma_database',
    collection_name='sample_data'
)
```

This means:

- the data is stored in the folder `chroma_database`
- the collection name is `sample_data`
- the embeddings are generated using the selected embedding model

### 5. Adding documents
The following line inserts all documents into the vector store:

```python
vector_store.add_documents(docs)
```

### 6. Searching documents
The notebook shows semantic search using:

```python
vector_store.similarity_search(query='Name any two female actress of bollywood', k=2)
```

This searches for the documents most similar to the given query.

It also shows:

```python
vector_store.similarity_search_with_score(query='Name any two female actress of bollywood', k=2)
```

This returns the similarity score along with the results.

### 7. Updating a document
A document is updated using:

```python
vector_store.update_document(document_id='...', document=updated_doc_hrithik)
```

This replaces an existing document in the database with a new version.

### 8. Deleting a document
A document is removed using:

```python
tvector_store.delete(ids='...')
```

This deletes a stored entry by its ID.

## How to run

1. Install the required packages:

```bash
pip install -r requirements.txt
```

2. Open and run the notebook `app.ipynb` in Jupyter.

3. Make sure your environment has access to the embedding model being used.

## Notes

- This example is beginner-friendly and shows the basic workflow of vector storage and retrieval.
- Chroma is useful for building semantic search systems, chatbots, and RAG-based applications.
- The project uses local persistence, so the database remains stored in the `chroma_database` folder.

## Learning takeaway

By the end of this notebook, you should understand:

- how to create embeddings from text
- how to store text in a vector database
- how to search for similar content
- how to update and delete stored documents
