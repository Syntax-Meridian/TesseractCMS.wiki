**Version notes:**
- **0.2**: Changed POST /api/pages to use a trimmed down request object schema.
- **0.1**: Initial draft.

```yaml
openapi: 3.0.0
info:
  title: TesseractCMS APIs
  version: 0.2.0
  description: The list of TeseractCMS APIs. **NOTE** - These are unsecured! Not ready for production use.
servers:
  - url: https://localhost:8080
paths:
  /api/pages:
    post:
      summary: Create a new page
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreatePageRequest'
      responses:
        '201':
          description: Page created
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
  /api/media:
    post:
      summary: Upload media
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              $ref: '#/components/schemas/MediaUploadRequest'
      responses:
        '201':
          description: Media uploaded
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/MediaUploadResponse'
  /api/pages/{id}:
    get:
      summary: Retrieve a page by ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Page details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Page'
    delete:
      summary: Delete a page by ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Page deleted
    patch:
      summary: Update a page by ID.
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Page'
      responses:
        '200':
          description: Page updated
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Page'
  /{slug}:
    get:
      summary: Retrieve a page by slug
      parameters:
        - name: slug
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Page details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Page'
components:
  schemas:
    Page:
      type: object
      additionalProperties: false
      required:
        - layoutType
        - contentData
        - lastModifiedAt
        - createdAt
        - published
      properties:
        id:
          type: string
          format: uuid
          description: A unique identifier for the page, using UUID version 4.
          example: "123e4567-e89b-12d3-a456-426614174000"
        slug:
          type: string
          description: A human-readable string that describes the page's purpose, used for URL paths.
          example: "about-us"
        layoutType:
          type: string
          description: The layout template type of the page. Determines the arrangement of content sections.
          enum:
            - single_column
            - dual_column
            - triple_column
          example: "dual_column"
        contentData:
          type: object
          description: Object bodies containing content for different sections based on the layoutType.
          oneOf:
            - $ref: '#/components/schemas/SingleColumnContent'
            - $ref: '#/components/schemas/DualColumnContent'
            - $ref: '#/components/schemas/TripleColumnContent'
        lastModifiedAt:
          type: integer
          format: int64
          description: The Unix timestamp when the page was last updated.
          example: 1616623200
        createdAt:
          type: integer
          format: int64
          description: The Unix timestamp when the page was created.
          example: 1616546800
        published:
          type: boolean
          description: Indicates whether the page is published and visible to viewers.
          example: true

    CreatePageRequest:
      type: object
      additionalProperties: false
      required:
        - layoutType
        - contentData
        - published
      properties:
        slug:
          type: string
          description: A human-readable string that describes the page's purpose, used for URL paths.
          example: "about-us"
        layoutType:
          type: string
          description: The layout template type of the page. Determines the arrangement of content sections.
          enum:
            - single_column
            - dual_column
            - triple_column
          example: "dual_column"
        contentData:
          type: object
          description: Object bodies containing content for different sections based on the layoutType.
          oneOf:
            - $ref: '#/components/schemas/SingleColumnContent'
            - $ref: '#/components/schemas/DualColumnContent'
            - $ref: '#/components/schemas/TripleColumnContent'
        published:
          type: boolean
          description: Indicates whether the page is published and visible to viewers.
          example: true


    SingleColumnContent:
      type: object
      additionalProperties: false
      properties:
        centerData:
          type: string
          description: Content for the center section of a single-column layout.
          example: "Welcome to our homepage!"

    DualColumnContent:
      type: object
      additionalProperties: false
      properties:
        leftData:
          type: string
          description: Content for the left section of a dual-column layout.
          example: "About Our Company"
        rightData:
          type: string
          description: Content for the right section of a dual-column layout.
          example: "Latest News and Updates"

    TripleColumnContent:
      type: object
      additionalProperties: false
      properties:
        leftData:
          type: string
          description: Content for the left section of a triple-column layout.
          example: "Navigation Menu"
        centerData:
          type: string
          description: Content for the center section of a triple-column layout.
          example: "Main Article Content"
        rightData:
          type: string
          description: Content for the right section of a triple-column layout.
          example: "Additional Resources"

    MediaUploadRequest:
      type: object
      additionalProperties: false
      properties:
        file:
          type: string
          format: binary
          description: The media file to be uploaded.
        altText:
          type: string
          description: Alternative text description of the media for accessibility purposes.
          nullable: true
        title:
          type: string
          description: A brief title for the media.
          nullable: true
        description:
          type: string
          description: A longer description of the media content.
          nullable: true
        tags:
          type: array
          items:
            type: string
          description: A list of tags associated with the media.
          nullable: true

    MediaUploadResponse:
      type: object
      properties:
        mediaId:
          type: string
          description: The unique identifier of the uploaded media.
```