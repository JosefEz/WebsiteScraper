Website Scraper
Overview
This Python project provides a Website class for scraping a webpage's title, text content, and hyperlinks. It uses the requests library to fetch webpage data and BeautifulSoup (from bs4) to parse and extract information from HTML.
Features

Fetches a webpage using a specified URL.
Extracts the webpage's title, body text, and all valid hyperlinks.
Cleans the body text by removing <script>, <style>, <img>, and <input> tags.
Provides a formatted output of the title and text content via the get_contents method.
Includes a User-Agent header to mimic a browser request, helping avoid blocks from websites.

Prerequisites

Python 3.x
Required libraries:
requests: For making HTTP requests.
beautifulsoup4: For parsing HTML.



Install the dependencies using pip:
pip install requests beautifulsoup4

Usage

Import the Website class and create an instance by passing a URL.
Access the extracted data using the instance's attributes or methods.

Example
from website import Website

# Create a Website object
website = Website("https://example.com")

# Get formatted title and text content
print(website.get_contents())

# Get list of hyperlinks
print("Links:", website.links)

Sample Output
Webpage Title:
Example Domain
Webpage Contents:
This domain is for use in illustrative examples in documents...

Links: ['https://www.iana.org/domains/example']

Code Structure

headers: A dictionary defining a User-Agent to mimic a Chrome browser, used in HTTP requests to avoid being blocked.
Website class:
__init__(url): Initializes the object, fetches the webpage, and extracts:
self.url: The input URL.
self.title: The webpage's title (or "No title found" if none exists).
self.text: Cleaned text from the <body> tag, with unwanted tags removed.
self.links: List of valid href values from <a> tags.


get_contents(): Returns a formatted string with the title and text content.



Limitations

Error Handling: The code does not handle network errors (e.g., failed HTTP requests). Consider adding try-except blocks for production use.
Link Processing: Links are not validated or converted (e.g., relative to absolute URLs).
Performance: Large webpages may slow down parsing. Consider adding limits for text extraction.
Ethical Scraping: Ensure compliance with the target website's robots.txt and terms of service. Add delays if scraping multiple pages to avoid overloading servers.

Potential Improvements

Add error handling for network issues or invalid URLs.
Resolve relative URLs to absolute URLs for links.
Support configurable User-Agent strings or rotation.
Add options to filter or limit extracted text or links.
Implement rate limiting for ethical scraping.

License
This project is unlicensed and provided as-is for educational purposes. Ensure you have permission to scrape any website before using this code.
