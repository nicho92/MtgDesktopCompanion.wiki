# Developer guide: `org.magic.services.tools`

This page is a quick reference for developers working with the utility classes in `src/main/java/org/magic/services/tools`. These classes are shared across the project, so prefer reusing them instead of duplicating file, UI, image, crypto, SQL, XML, or plugin-helper logic.

## Package overview

| Class | Main responsibility |
| --- | --- |
| `BeanTools` | Reflection and bean helpers: JSON export, property inspection, template replacement, cloning. |
| `CardKingdomTools` | Card Kingdom-specific card name and set-name formatting. |
| `Chrono` | Lightweight stopwatch for elapsed-time measurements. |
| `CryptoUtils` | Encryption, hashes, Base64, secure random values, certificates, UUIDs. |
| `FileTools` | Audited file I/O, ZIP handling, directory operations, temp files, JSON reads. |
| `GithubUtils` | GitHub release API helper for update/release metadata. |
| `ImagePoster` | Uploads an image URL to Postimages and returns the direct image link. |
| `ImageTools` | Image detection, conversion, resize, blur, rotation, encoding, and rendering helpers. |
| `MemoryTools` | Object memory-footprint helpers backed by `GraphLayout`. |
| `MTG` | Convenience facade for core MTG Companion services: properties, language, plugins, notifications. |
| `MTGArenaTools` | Parses MTG Arena detailed logs for account, collection, and deck payloads. |
| `POMReader` | Reads Maven artifact version metadata from `pom.properties`. |
| `SQLTools` | SQL DDL/DML string builder for project database tables using jOOQ. |
| `UITools` | Swing/SwingX UI helpers, parsing/formatting helpers, table helpers, browser integration. |
| `WooCommerceTools` | WooCommerce REST client wrapper and JSON attribute helpers. |
| `XMLTools` | Secure XML `DocumentBuilder` creation and XPath node selection. |

## General usage notes

- Most classes are static utility classes with private constructors. Do not instantiate them unless the class exposes stateful behavior (`Chrono`, `GithubUtils`, `ImagePoster`, `MTGArenaTools`, `SQLTools`).
- `FileTools` records file access through `AbstractTechnicalServiceManager`. Use it when project code should appear in technical audit logs.
- `UITools` should stay UI-focused. Avoid adding business logic there; prefer services or model classes.
- `CryptoUtils` contains convenience helpers, but MD5 is legacy and should not be used for password storage. Use `generatePasswordHash`/`verifyPassword` for passwords.
- `GithubUtils` and `ImagePoster` perform network calls and should not be used from the Swing event-dispatch thread without a worker.

## `BeanTools`

Reflection helper for JavaBean-style objects. It uses Apache BeanUtils/PropertyUtils and the project JSON export implementation.

| Function | Description |
| --- | --- |
| `toJson(Object o)` | Serializes an object through `JsonExport`. Useful for debugging or generic JSON payloads. |
| `toMemory(Object o)` | Returns a printable memory layout summary using `MemoryTools.statInstanceToString`. |
| `toString(Object o, String separator)` | Builds a line-by-line property dump using the supplied key/value separator. Logs and returns an empty/partial string on reflection errors. |
| `describe(Object o)` | Returns a key-sorted `Map<String,Object>` of bean properties. Returns an empty map on failure. |
| `readProperty(Object o, String k)` | Reads a nested bean property path, such as `edition.set`, returning `null` if it cannot be read. |
| `createString(Object mc, String text)` | Replaces `{property}` tokens in a template with property values read from `mc`. Useful for card export naming patterns. |
| `cloneBean(T ed)` | Performs an Apache BeanUtils shallow bean clone and propagates reflection exceptions. |

## `CardKingdomTools`

Normalizes MTG Companion card data into the naming conventions expected by Card Kingdom exports and lookups.

| Function | Description |
| --- | --- |
| `getCKFormattedName(MTGCard card)` | Returns a Card Kingdom-compatible card name. Handles split/non-split layouts, tokens, selected accented characters, showcase/retro frame suffixes, promo suffixes, duel deck anthology naming, and a few known card-name exceptions. |
| `getCKFormattedSet(MTGCard card)` | Returns a Card Kingdom-compatible set name. Uses `PluginsAliasesProvider`, adjusts token and showcase sets, normalizes Duel Decks Anthology, and maps selected promo cards to `Promotional`. |

## `Chrono`

Small stateful stopwatch around `System.currentTimeMillis()`.

| Function | Description |
| --- | --- |
| `Chrono()` | Creates a stopwatch instance. Call `start()` before reading elapsed time. |
| `start()` | Stores the current timestamp. |
| `stop()` | Returns elapsed seconds since `start()`. |
| `stopInMillisecond()` | Returns elapsed milliseconds since `start()`. |

## `CryptoUtils`

Security and random utility methods. Most methods are static and return fallback values when the requested secure random algorithm is unavailable.

| Function | Description |
| --- | --- |
| `encrypt(String strToEncrypt, String secret)` | Encrypts text using Jasypt `AES256TextEncryptor` with the provided password. |
| `decrypt(String strToDecrypt, String secret)` | Decrypts text previously encrypted with the same secret. |
| `getMD5(byte[] input)` | Computes a lowercase MD5 digest from bytes. Legacy/non-password use only. |
| `generateMD5(String s)` | Computes an uppercase MD5 digest from a string. Legacy/non-password use only. |
| `verifyPassword(String inputPassword, String storedHash)` | Checks a plaintext password against a BCrypt hash. |
| `generatePasswordHash(String inputPassword)` | Creates a salted BCrypt password hash. |
| `toBase64(byte[] str)` | Encodes bytes as Base64 text. |
| `fromBase64(String s)` | Decodes Base64 text into bytes. |
| `randomInt(int i)` | Returns a secure random integer below `i`, or `-1` on algorithm failure. |
| `randomLong()` | Returns a secure random long, or `-1L` on algorithm failure. |
| `getCertificates(File keystoreFile, String password)` | Loads a keystore and returns all X.509 certificates it contains. |
| `randomDouble()` | Returns a secure random double between `0.0` and `1.0`, or `-1.0` on failure. |
| `randomDouble(double bound)` | Returns a secure random double below `bound`, or `-1.0` on failure. |
| `randomBoolean()` | Returns a secure random boolean, or `false` on failure. |
| `randomString(Integer tokensize)` | Generates an alphanumeric secure random string of the requested length. |
| `sha256Hex(String string)` | Computes a SHA-256 hex digest. |
| `uuid()` | Returns a random UUID string. |

## `FileTools`

Central file helper. Many methods create `FileAccessInfo` entries for the technical audit service, so this class is preferred over raw Commons IO/Guava calls when audit visibility matters.

| Function | Description |
| --- | --- |
| `saveFile(File f, byte[] content)` | Creates/touches a file, writes binary content, and records a create audit event. |
| `linesCount(File f)` | Reads all lines with the default encoding and returns the count, or `-1` on error. |
| `saveFile(File f, String data)` | Writes text using the default project encoding. |
| `saveFile(File f, String data, Charset enc)` | Writes text using a supplied encoding. The filename is sanitized before writing. |
| `saveLargeFile(File f, String data, Charset enc)` | Streams text into a file using a buffer to avoid one large write call. |
| `saveProperties(File f, Properties props)` | Stores Java properties and records a write audit event. |
| `loadProperties(File f, Properties props)` | Clears and loads Java properties from a file. |
| `deleteFile(File f)` | Deletes a sanitized filename and records a delete audit event. |
| `readFileAsBinary(File f)` | Reads an entire file into a byte array. |
| `readUTF8(ByteBuffer buf)` | Reads a length-prefixed UTF-8 string from a byte buffer. |
| `readFile(File f)` | Reads text using the default project encoding. Returns an empty string if the file is missing. |
| `readFile(File f, Charset charset)` | Reads text using a supplied encoding. Returns an empty string if the file is missing. |
| `readJson(File f)` | Reads a file and parses the content as JSON through `URLTools.toJson`. |
| `extractConfig(File fzip)` | Creates a ZIP archive of configuration files, excluding `logs` and `data`. |
| `writeSetRecognition(File f, MTGEdition ed, int sizeOfSet, List<DescContainer> desc)` | Writes binary set-recognition data: set code, set size, descriptor count, and descriptor payloads. |
| `getBuffer(File f)` | Reads a file into a flipped `ByteBuffer`. |
| `unzip(File fileZip, File dest)` | Extracts a ZIP file into an existing destination directory and records read/write audit events. |
| `unZipIt(File src, File dst)` | Extracts ZIP stream content into a destination file, then deletes the source archive. Logs errors instead of throwing them. |
| `copyDirJarToDirectory(String path, File writeDirectory)` | Copies matching entries from the running application JAR into a directory. |
| `readAllLines(File f)` | Reads all lines with the default project encoding and records a read audit event. |
| `daysBetween(File temp)` | Returns days between the file's last modified time and now. |
| `copyURLToFile(URL resource, File conf)` | Downloads a URL into a file and records a write audit event. |
| `forceMkdir(File dataDir)` | Ensures a directory exists and records a create audit event. |
| `cleanDirectory(File file)` | Removes all contents of a directory while keeping the directory. |
| `sizeOfDirectory(File file)` | Returns recursive directory size in bytes. |
| `deleteDirectory(File file)` | Deletes a directory recursively and records a delete audit event. |
| `copyInputStreamToFile(InputStream content, File dest)` | Copies an input stream to a file and records a write audit event. |
| `sizeOf(File file)` | Returns file or directory size in bytes. |
| `moveFileToDirectory(File f, File dest, boolean b)` | Moves a file into a directory, delegating overwrite/create-directory behavior to Commons IO. |
| `listFiles(File edDir, WildcardFileFilter wildcardFileFilter, IOFileFilter instance)` | Lists files matching the supplied wildcard and IO filters. |
| `createTempFile(String string, String fileExtension)` | Creates an audited temporary file under `MTGConstants.DATA_DIR/tmp`. |

## `GithubUtils`

Singleton-style helper that reads MTG Desktop Companion GitHub release metadata from `MTGConstants.MTG_DESKTOP_GITHUB_RELEASE_API`.

| Function | Description |
| --- | --- |
| `inst()` | Returns the singleton instance, creating it and fetching release metadata on first use. |
| `setUpdateToPreRelease(boolean b)` | Includes or excludes prereleases when selecting the current release, then refreshes the selected release. |
| `getReleases()` | Returns the cached GitHub releases JSON array. |
| `getSelectedRelease()` | Returns the currently selected release JSON object. |
| `setSelectedRelease(int index)` | Selects a release by index in the cached release array. |
| `getReleaseURL()` | Returns the selected release HTML URL. |
| `getReleaseContent()` | Returns the selected release body text. |
| `getAuthor()` | Returns the selected release author's GitHub login. |
| `getVersion()` | Returns the selected release tag name. |
| `getVersionName()` | Returns the selected release display name. |
| `getAvatar()` | Downloads and returns the selected release author's avatar image, or `null` on failure. |
| `downloadCount()` | Sums download counts for the first asset of each release that has assets. |

## `ImagePoster`

Stateful Postimages upload helper. Use this from background workers because it performs HTTP calls.

| Function | Description |
| --- | --- |
| `setExpirationDay(int expirationDay)` | Sets the Postimages expiration value used for subsequent uploads. Defaults to `1`. |
| `upload(String wallUrl)` | Posts an image URL to Postimages and returns the direct image URL from the response page. Throws `IOException` if upload or response parsing fails. |

## `ImageTools`

Image manipulation and conversion helpers for Swing icons, buffered images, encoded images, and card art processing.

| Function | Description |
| --- | --- |
| `isImage(File f)` | Returns whether the file can be read as an image. |
| `isImage(byte[] array)` | Returns whether the byte array can be read as an image. |
| `isImage(Path f)` | Returns whether the path can be read as an image. |
| `rotate(BufferedImage img, double angle)` | Rotates an image by degrees, expanding the output canvas to fit the result. |
| `fastBlur(BufferedImage src, int radius, double scale)` | Downscales, blurs, and upscales an image for faster blur effects. |
| `blurImage(BufferedImage src, int radius)` | Applies a convolution blur with the requested radius. |
| `getScaledImage(BufferedImage src)` | Produces a scaled image sized for project card-image display conventions. |
| `splitManaImage()` | Splits the bundled mana symbol sheet into individual buffered images. |
| `toByteArray(BufferedImage o)` | Encodes a buffered image to bytes. |
| `fromByteArray(byte[] imagebytes)` | Decodes bytes into a buffered image. |
| `saveImage(BufferedImage img, File f, String format)` | Writes an image in the requested format. |
| `trimAlpha(BufferedImage img)` | Crops transparent borders based on alpha content. |
| `scaleResize(BufferedImage img, int width)` | Resizes an image to the given width while preserving aspect ratio. |
| `mirroring(BufferedImage image)` | Returns a horizontally mirrored image. |
| `initGraphics(Graphics2D g2d)` | Applies common quality rendering hints to a graphics context. |
| `resize(Image img, int newH, int newW)` | Resizes an image to explicit height/width and returns a buffered image. |
| `imageToBufferedImage(Image im)` | Converts any `Image` to a compatible `BufferedImage`. |
| `joinBufferedImage(List<Image> imgs)` | Joins images horizontally into one image. |
| `toImage(byte[] img)` | Decodes bytes into a buffered image. |
| `resize(Icon icon, int newH, int newW)` | Resizes an icon to explicit height/width. |
| `resize(Icon icon, Dimension d)` | Resizes an icon to a supplied dimension. |
| `readBase64(String base)` | Decodes a Base64 data URL/string into a buffered image. |
| `saveImageInPng(BufferedImage img, File f)` | Writes a PNG image with project-specific encoding settings. |
| `toMM(double d)` | Converts pixels to millimeters using the configured DPI constant. |
| `toPX(double val)` | Converts millimeters to pixels using the configured DPI constant. |
| `readLocal(URL url)` | Reads an image from a local URL/resource. |
| `read(File file)` | Reads a file into a buffered image. |
| `read(byte[] imageInByte)` | Reads bytes into a buffered image. |
| `read(InputStream inputStream)` | Reads an input stream into a buffered image. |
| `write(BufferedImage bi, String formatName, ByteArrayOutputStream baos)` | Writes an image to an output stream in the requested format. |
| `toImage(Icon icon)` | Paints an icon into a buffered image. |

## `MemoryTools`

Object memory inspection helpers based on Java Object Layout (`GraphLayout`).

| Function | Description |
| --- | --- |
| `statInstanceToString(Object classe)` | Returns a human-readable footprint summary for an object graph. |
| `sizeOf(Object classe)` | Returns total object-graph size in bytes. |

## `MTG`

Convenience facade for common controller, language, plugin, and notification operations.

| Function | Description |
| --- | --- |
| `readPropertyAsBoolean(String property)` | Reads an application property from `MTGControler` and parses it as a boolean. |
| `lang(String key)` | Returns a localized string through `LanguageService`. |
| `capitalize(String key, Object... o)` | Localizes a key with arguments, lowercases it, then capitalizes it. |
| `capitalize(String key)` | Localizes a key, lowercases it, then capitalizes it. |
| `getEnabledPlugin(Class<T> t)` | Returns the enabled plugin for a plugin type. |
| `listEnabledPlugins(Class<T> t)` | Returns enabled plugins for a plugin type. |
| `getPlugin(String name, Class<T> type)` | Returns a named plugin of the requested type. |
| `listPlugins(Class<T> t)` | Returns all plugins of the requested type. |
| `notifyError(String msg)` | Sends an error notification through the enabled notifier plugin. |

## `MTGArenaTools`

Parser for MTG Arena detailed log files. The constructor loads the log content once, and each read method extracts the last JSON payload for a known token.

| Function | Description |
| --- | --- |
| `MTGArenaTools(File arenaFile)` | Reads the Arena log file into memory. |
| `readCollection()` | Extracts and parses the `PlayerInventory.GetPlayerCardsV3` JSON payload. |
| `readDecks()` | Extracts and parses the `Deck.GetDeckListsV3` JSON payload. |
| `getAccount()` | Extracts the account name after `Successfully logged in to account:`. |

## `POMReader`

Maven metadata helper.

| Function | Description |
| --- | --- |
| `readVersionFromPom(Class<?> clazz, String pomProperties)` | Reads `pom.properties` from the classpath using the supplied class loader and returns the `version` property, or `null` if unavailable. |

## `SQLTools`

jOOQ-backed SQL generator for database bootstrap/update code. Construct it with a `SQLDialect` matching the target database.

| Function | Description |
| --- | --- |
| `SQLTools(SQLDialect dialect)` | Creates a `DSLContext` configured for the requested dialect. |
| `selectAll(String tableName)` | Builds `SELECT * FROM <tableName>`. |
| `insertDefaultCollections()` | Builds an insert statement for default collection names from `MTGConstants.DEFAULT_COLLECTION_NAME`. |
| `createIndex(String table, String column)` | Builds a `CREATE INDEX IF NOT EXISTS` statement named `idx_<table>_<column>`. |
| `insertMainContact()` | Builds an insert statement for the default main contact. |
| `createCustomCards()` | Builds DDL for the `customcards` table. |
| `createCustomSets()` | Builds DDL for the `customsets` table. |
| `createTableTechnicalAudit()` | Builds DDL for the `technicalAudit` table. |
| `createTableDecks()` | Builds DDL for the `decks` table. |
| `createTableSealed()` | Builds DDL for the `sealed` table. |
| `createTableNews()` | Builds DDL for the `news` table. |
| `createTableAlerts()` | Builds DDL for the `alerts` table. |
| `createTableStocks()` | Builds DDL for the `stocks` table. |
| `createTableCollections()` | Builds DDL for the `collections` table. |
| `createTableContacts()` | Builds DDL for the `contacts` table. |
| `createTableTransactions()` | Builds DDL for the `transactions` table. |
| `createTableGed()` | Builds DDL for the `ged` table. |
| `createTableAnnounces()` | Builds DDL for the `announces` table. |

## `UITools`

Large collection of Swing/SwingX UI utilities plus shared parsing and formatting helpers. Keep UI behavior here, not domain workflows.

| Function | Description |
| --- | --- |
| `getComponentIndex(Component component)` | Returns a component's index inside its parent, or `-1` if not found. |
| `setDefaultRenderer(JTable table, TableCellRenderer render)` | Applies the same renderer to each table column. |
| `humanReadableSize(long bytes)` | Formats byte counts as B, kB, MB, GB, or TB. |
| `getPandomiumInstance()` | Lazily creates and starts a shared Pandomium browser instance. |
| `buildCategorizedMenu(JPopupMenu menu, JMenuItem it, MTGCardsExport exp)` | Adds export menu items directly or under a category submenu. |
| `browse(String uri)` | Opens a URI with `Desktop.browse` and logs failures. |
| `createNewTable(TableModel mod, boolean enableFilter)` | Creates a configured `JXTable` with project defaults, optional filtering, column controls, renderers, drag support, and popup actions. |
| `stringLineSplit(String s, boolean removeBlank)` | Splits a string by line separators, optionally removing blank lines. |
| `createGridBagConstraints(Integer anchor, Integer fill, int col, int line)` | Creates `GridBagConstraints` with default spans, weights, and insets. |
| `createGridBagConstraints(Integer anchor, Integer fill, int col, int line, int w, int h, double wx, double wy)` | Creates fully parameterized `GridBagConstraints`. |
| `createSearchField()` | Creates a search text field with the localized placeholder text. |
| `autocomplete(JTextField txtSearch)` | Adds word autocomplete behavior to a text field based on `stringLineSplit`. |
| `createComboboxPlugins(Class<T> classe, boolean all)` | Creates a plugin combo box, optionally including all plugins or only enabled plugins. |
| `createBindableJButton(String text, Icon ic, int key, String name)` | Creates a button and binds its keyboard shortcut. |
| `bindJButton(JButton b, int key, String name)` | Registers a Ctrl+key binding that triggers the button click action. |
| `createComboboxEditions(List<MTGEdition> value, SIZE s)` | Creates an edition combo box with an icon renderer sized by `SIZE`. |
| `createComboboxEditions()` | Creates an edition combo box from the enabled cards provider's editions. |
| `createCombobox(T[] items)` | Creates a combo box from an array with a standard autocomplete decorator. |
| `createCombobox(List<T> items)` | Creates a combo box from a list with a standard autocomplete decorator. |
| `createComboboxCollection()` | Creates a collection combo box from `MTGControler` collection names. |
| `parseDouble(String text)` | Parses localized numeric text into a `Double`, returning `0.0` on parse failure. |
| `roundDouble(double d)` | Rounds a double to two decimals. |
| `formatDouble(Object f)` | Formats a number with default format and dot decimal separator. |
| `formatDouble(Object f, Character separator)` | Formats a number with default format and custom decimal separator. |
| `formatDouble(Object f, String format, Character separator)` | Formats a number with custom `DecimalFormat` pattern and separator. |
| `initTableFilter(JXTable table)` | Adds a `TableRowSorter`, auto-complete row filter, and filter header to a table. |
| `initTableVisibility(JXTable table, GenericTableModel<T> model)` | Adds the model's visibility menu to the table popup menu. |
| `initCardToolTipTable(JTable table, Integer cardNamePos, Integer edPos, Integer idPos, Integer langPos)` | Adds card preview tooltip behavior to a table using model columns for card identity. |
| `getTableSelections(JTable tableCards, int columnID)` | Returns selected model values from a column, converting view rows to model rows. |
| `getTableSelection(JTable tableCards, int columnID)` | Returns the first selected model value from a column, or `null`. |
| `getModelValueAt(JTable tableCards, int row, int column)` | Reads a table value after converting a view row to model row. |
| `applyDefaultSelection(Component pane)` | Requests focus on the first button found in a component tree. |
| `parseGMTDate(String gmtDate)` | Parses GMT HTTP-style dates with `EEE, d MMM yyyy HH:mm:ss z`. |
| `parseDate(String indexDate)` | Parses a date with the default project date pattern. |
| `parseDate(String indexDate, String format)` | Parses a date with a custom format and English locale. |
| `parseDate(String indexDate, String format, Locale local)` | Parses a date with a custom format and locale. |
| `formatDate(Date indexDate)` | Formats a date with the default project date pattern. |
| `formatDate(Date indexDate, String format)` | Formats a date with a custom pattern. |
| `formatDate(Instant date)` | Converts an instant to a date and formats it with the default project pattern. |
| `formatDateTime(Date indexDate)` | Formats a date with the default project date-time pattern. |
| `addTab(JTabbedPane pane, MTGUIComponent comp)` | Adds an `MTGUIComponent` tab with title and icon. |
| `daysBetween(Instant d1, Instant d2)` | Returns the number of whole days between two instants. |
| `getSelectedRows(JXTable table)` | Returns selected rows converted from view indexes to model indexes. |
| `setSorter(JTable table, int i, NumberSorter numberSorter)` | Installs a row sorter and comparator for a column. |
| `sort(JTable table, int index, SortOrder order)` | Applies a single-column sort order. |
| `replaceSpecialCharacters(String str, String with)` | Replaces non-alphanumeric characters with the supplied replacement string. |
| `createFlowPanel(JComponent... of)` | Creates a left-aligned flow panel containing components. |
| `createFlowCenterPanel(JComponent... of)` | Creates a centered flow panel containing components. |
| `generateRoundedIcon(Color color)` | Creates a small rounded color icon, typically for legends/status indicators. |

## `WooCommerceTools`

WooCommerce helper for account key generation, client creation, REST pagination, and JSON attribute payloads.

| Function | Description |
| --- | --- |
| `generateKeysForWooCommerce()` | Generates a consumer key/secret pair using WooCommerce's `ck_`/`cs_` prefixes and SHA-256 digests of UUIDs. |
| `newClient(AccountAuthenticator p)` | Builds a WooCommerce client from an authenticator's `KEY`, `SECRET`, `WEBSITE`, and `VERSION` properties. |
| `newClient(String key, String secret, String website, String version)` | Creates a configured WooCommerce client and overrides common REST methods for this project. |
| `update(String endpointBase, int id, Map<String,Object> object)` | Client override: sends a PUT request to update an entity and returns the JSON object as a map. |
| `create(String endpointBase, Map<String,Object> object)` | Client override: sends a POST request to create an entity and returns the JSON object as a map. |
| `getAll(String endpoint)` | Client override: delegates to paginated `getAll(endpoint, Map.of())`. |
| `getAll(String endpoint, Map<String,String> vars)` | Client override: retrieves paginated resources until a page returns fewer than 100 items. |
| `get(String endpointBase, int id)` | Client override: fetches an entity by ID and returns the JSON object as a map. |
| `delete(String endpointBase, int id)` | Client override: deletes an entity by ID. |
| `batch(String endpointBase, Map<String,Object> object)` | Client override: sends a batch POST request and returns the JSON object as a map. |
| `createAttributes(String key, String val, boolean visible)` | Creates a WooCommerce attribute JSON object with one option. |
| `createAttributes(String key, String[] val, boolean visible)` | Creates a WooCommerce attribute JSON object with several options. |
| `entryToJsonArray(String string, String value)` | Creates a one-entry JSON array object containing `name` and `option` properties. |

## `XMLTools`

XML helper designed to avoid common XXE/XML external entity issues.

| Function | Description |
| --- | --- |
| `createSecureXMLDocumentBuilder()` | Creates a `DocumentBuilder` with external DTD/schema access disabled, secure processing enabled, XInclude disabled, and entity expansion disabled. Logs and returns `null` if builder creation fails. |
| `parseNodes(Document doc, String expression)` | Evaluates an XPath expression against a DOM document and returns the result as a `NodeList`. |

## When adding new helpers

1. Add new helper methods to the most specific existing class. If the method mixes concerns, create a new service instead of expanding a broad utility class.
2. Prefer methods that accept explicit inputs and return values instead of reading global state.
3. Keep network and filesystem operations out of the Swing event-dispatch thread.
4. Add tests for parsing, formatting, and transformation helpers when behavior can be validated without starting the full application.
5. Update this page when adding, removing, or changing public helper methods in `org.magic.services.tools`.
