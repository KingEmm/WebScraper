# C++ Web Scraper

## Overview

This project is a web scraper being developed from scratch using C++. Its goal is to establish network connections with web servers, send HTTP requests, receive server responses, and extract useful information from web pages.

The project focuses on understanding how web communication works at a lower level rather than relying entirely on high-level web scraping libraries.

As a software engineer, I'm using this project to strengthen my understanding of C++ network programming, TCP socket communication, HTTP protocols, and secure communication using OpenSSL and TLS.

The long-term goal is to build a functional web scraper with a modular architecture that handles network communication, secure data transmission, HTTP responses, and HTML processing.

### Project Goals

- Implement TCP socket communication using Windows Winsock.
- Establish secure HTTPS connections using OpenSSL and TLS.
- Understand HTTP request and response handling.
- Implement mechanisms for receiving and processing server responses.
- Extract useful information from HTML documents.
- Develop a modular and maintainable C++ application.

### Software Demo Video

[Watch the Project Introduction and Development Environment Setup](https://youtu.be/1B1WoyycN4s?is=a0On4GWjLg2L4ij2)
[Watch the Project Milestone devlopment](https://youtu.be/CmIiYTFGiJg)

## Development Environment

The project is developed using:

- **IDE:** Microsoft Visual Studio Community
- **Build System:** CMake
- **Dependency Manager:** Microsoft vcpkg
- **Networking API:** Windows Sockets (Winsock)
- **Security Library:** OpenSSL
- **Version Control:** Git and GitHub

### Programming Language

**C++**

C++ is used for implementing networking functionality, managing socket connections, handling HTTP communication, and processing received data.

The project also uses OpenSSL to implement TLS-based secure communication, protecting data exchanged between the scraper and remote web servers.

## Future Work

Although the project currently focuses on establishing secure network connections, communicating with web servers, and processing received HTML responses, several improvements are planned to expand its functionality and reliability.

The following are some of the planned improvements:

- **URL Parsing and Request Handling:** Implement a URL parser that extracts the scheme, hostname, port, path, and query parameters. This will allow the scraper to request specific resources instead of always requesting the root page.

- **HTTP Response Processing:** Develop a more complete HTTP response parser to handle status codes, response headers, content lengths, and chunked transfer encoding. Also, improve support for redirects and different server responses.

- **Improved HTML Parsing:** Develop a more structured HTML parser that builds a parent-child relationship between elements, handles nested tags more reliably, and supports HTML entities and other common HTML structures.

- **Data Extraction and CSV Export:** Extend the extraction functionality to allow specific HTML elements and attributes to be selected and exported into CSV files. Improve CSV formatting and escaping to ensure extracted data is stored correctly.

- **Networking and Resource Management:** Improve socket and TLS resource management, introduce configurable connection timeouts, strengthen error handling, and make certificate configuration more flexible.

- **Testing and Cross-Platform Support:** Introduce automated tests for URL parsing, HTTP response processing, and HTML extraction. Explore abstracting the networking layer to make future support for other operating systems possible.

These improvements will help evolve the project into a more reliable and maintainable C++ web scraping application while providing opportunities to explore lower-level networking, HTTP communication, and data processing.

## Useful Websites

- [Microsoft Winsock Documentation](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2)
- [OpenSSL Documentation](https://docs.openssl.org/)
- [CMake Documentation](https://cmake.org/documentation/)
- [Microsoft vcpkg Documentation](https://learn.microsoft.com/en-us/vcpkg/)
- [HTTP RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [MDN HTTP Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)

