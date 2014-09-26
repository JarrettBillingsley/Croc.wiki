# Documentation Comments

Well-documented code is important. There's not much more frustrating than getting a library or program whose interfaces and inner workings have to be teased out from the code itself. But writing documentation can be a chore. No one wants to extract function signatures, declaration names, methods and fields manually, and as a result, manual documentation can easily get out-of-sync with the actual code. Someone much smarter than me came up with the idea of embedding documentation within the code itself by means of specially-interpreted comments.

**Documentation comments** (or just "doc comments") are regular comments whose contents may be extracted from the code during compilation, be packaged up along with some pertinent information about the things they document, and be output in some other form. They are unobtrusive, growing naturally from the comments many people make to themselves about the purpose or functionality of program objects. They fit in naturally with the syntax, as they are normal comments, and simple parsers can simply ignore them as a result. They are close to the code they document, and while there is no guarantee that they will be kept up-to-date or accurate, there's at least a better chance that they will. They also remove the need for gathering boilerplate information that the compiler can determine automatically.

The doc comment specification is split into several pages:

 * [Lexical and Syntactic](Spec_DocComments_LexAndSyntax) - How the doc comments are processed during the lexical and syntactic phases of compilation
 * [Markup](Spec_DocComments_Markup) - The simple markup language used inside doc comments to structure and format text
 * [Internal Representation](Spec_DocComments_IR) - The structured data representation that the compiler transforms raw doc comment text into
 * [Building Doc Tables](Spec_DocComments_Building) - How the doc table hierarchy is built up from code
 * [Output](Spec_DocComments_Output) - How the doc IR can be output, as raw information or AST attachments or formatted documentation