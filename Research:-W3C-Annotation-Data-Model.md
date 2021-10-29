# **Research: W3C Annotation Model**

W3C Annotation Data Model basically defines relationships between two distinct resources. Comments on a blog post, mentions in tweets, ratings in App Store, tags in a text can be common examples. So I mentioned about relationship between resources. These are called **body** and **target**. And **Annotation** mainly consists of these two resources. There are many resources that we can use in **Annotation** which I will share the examples about from **[W3C website.](https://www.w3.org/TR/annotation-model/)**

![annotation-model](https://github.com/Swe574-Group4/Swe574-Group4/blob/main/images/w3c-annotation.png)

Below I shared the important parts of **W3C Annotation Model:**

1. [Terminology: ](https://www.w3.org/TR/annotation-model/#terminology) Describes each item in the model.
2. [Web Annotation Principles: ](https://www.w3.org/TR/annotation-model/#web-annotation-principles) Shares strict rules and best practices.
3. [Annotation Model](https://www.w3.org/TR/annotation-model/#annotations)  
![annotation-model-table](https://github.com/Swe574-Group4/Swe574-Group4/blob/main/images/w3c-annotation-model.png)  
**Example 1: Basic Model**
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```
4. [Textual Body: ](https://www.w3.org/TR/annotation-model/#embedded-textual-body) This can be used in our application.  
**Example 2: Textual Body**  
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno7",
  "type": "Annotation",
  "body": {
    "type": "TextualBody",
    "value": "Comment text",
    "format": "text/plain"
  },
  "target": "http://example.org/target1"
}
```
5. [Motivation and Purpose: ](https://www.w3.org/TR/annotation-model/#motivation-and-purpose) I really suggest you to look at this one.  
**Example 3: Motivation**  
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno15",
  "type": "Annotation",
  "motivation": "bookmarking",
  "body": [
    {
      "type": "TextualBody",
      "value": "readme",
      "purpose": "tagging"
    },
    {
      "type": "TextualBody",
      "value": "A good description of the topic that bears further investigation",
      "purpose": "describing"
    }
  ],
  "target": "http://example.com/page1"
}
```  
6. [Selectors: ](https://www.w3.org/TR/annotation-model/#selectors) Specifically look for XPath, Text Quote, Text Position selectors.  
**Example 4: XPath Selector**  
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno22",
  "type": "Annotation",
  "body": "http://example.org/note1",
  "target": {
    "source": "http://example.org/page1.html",
    "selector": {
      "type": "XPathSelector",
      "value": "/html/body/p[2]/table/tr[2]/td[3]/span"
    }
  }
}
```    
**Example 5: Text Quote Selector**  
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno23",
  "type": "Annotation",
  "body": "http://example.org/comment1",
  "target": {
    "source": "http://example.org/page1",
    "selector": {
      "type": "TextQuoteSelector",
      "exact": "anotation",
      "prefix": "this is an ",
      "suffix": " that has some"
    }
  }
}
```  
**Example 6: Text Position Selector**  
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno24",
  "type": "Annotation",
  "body": "http://example.org/review1",
  "target": {
    "source": "http://example.org/ebook1",
    "selector": {
      "type": "TextPositionSelector",
      "start": 412,
      "end": 795
    }
  }
}
``` 