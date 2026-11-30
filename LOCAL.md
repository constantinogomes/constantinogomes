## Serving the Blog Locally

This blog is generated using [Hugo](https://gohugo.io/). To serve the blog locally and preview your changes, follow these steps:

1. **Install Hugo**: If you don't have Hugo installed, you can download it from the [Hugo releases page](https://github.com/gohugoio/hugo/releases) and follow the installation instructions for your operating system.

2. **Clone the Repository**:
   ```bash
   git clone https://github.com/gomeswiths/GomesWithS.github.io GomesWithS
   cd GomesWithS
   ```

3. **Serve the Site Locally:**
    ```bash
    hugo server -D
    ```
    
    The -D flag is used to include content marked as draft. You can omit this flag if you only want to serve published content.

4. **Access the Site:** Open your web browser and go to http://localhost:1313 to see the site in action.
