# Color-Language-Compiler
package ColorCOMP;

import java.util.*;
import java.io.*;

/**
 * ============================================================
 *   COLOR LANGUAGE COMPILER  -  Java Version
 *   52 keywords - Color names replacing Java keywords
 *   Phases: Lexical -> Syntax -> Semantic -> IC -> Execution
 * ============================================================
 *
 *  COLOR LANGUAGE KEYWORDS:
 *  crimson=int, amber=float, green=boolean, orange=byte,
 *  brown=char, silver=double, cobalt=long, redblue=short,
 *  grayblue=var, rose=if, lime=else, blueblue=while,
 *  navy=for, gold=do, yellow=break, cyan=continue,
 *  redgold=switch, pink=case, gray=default, bluegreen=return,
 *  maroon=goto, white=class, emerald=public, scarlet=private,
 *  lavender=protected, blackwhite=static, blackblue=void,
 *  coral=final, indigo=extends, jade=implements, azure=interface,
 *  violet=enum, graypink=super, whiteblue=this, magenta=new,
 *  bluerose=try, purple=catch, teal=finally, greenblue=throw,
 *  redpink=throws, ruby=import, olive=package, black=const,
 *  ivory=native, pinkgold=strictfp, blueblack=synchronized,
 *  goldblue=transient, greenred=volatile, whiteblack=_,
 *  sapphire=instanceof, blue=assert
 *  print = System.out.println  (builtin)
 *  scarletblue = Scanner input (builtin)
 */

public class ColorCompiler {

    // ============================================================
    // TOKEN TYPES
    // ============================================================
    enum TokenType {
        // Literals and identifiers
        TOK_INT_LIT, TOK_FLOAT_LIT, TOK_STR_LIT, TOK_IDENT,

        // Types
        TOK_CRIMSON,   // int
        TOK_AMBER,     // float
        TOK_GREEN,     // boolean
        TOK_ORANGE,    // byte
        TOK_BROWN,     // char
        TOK_SILVER,    // double
        TOK_COBALT,    // long
        TOK_REDBLUE,   // short
        TOK_GRAYBLUE,  // var

        // Control flow
        TOK_ROSE,      // if
        TOK_LIME,      // else
        TOK_BLUEBLUE,  // while
        TOK_NAVY,      // for
        TOK_GOLD,      // do
        TOK_YELLOW,    // break
        TOK_CYAN,      // continue
        TOK_REDGOLD,   // switch
        TOK_PINK,      // case
        TOK_GRAY,      // default
        TOK_BLUEGREEN, // return
        TOK_MAROON,    // goto

        // OOP
        TOK_WHITE,      // class
        TOK_EMERALD,    // public
        TOK_SCARLET,    // private
        TOK_LAVENDER,   // protected
        TOK_BLACKWHITE, // static
        TOK_BLACKBLUE,  // void
        TOK_CORAL,      // final
        TOK_INDIGO,     // extends
        TOK_JADE,       // implements
        TOK_AZURE,      // interface
        TOK_VIOLET,     // enum
        TOK_GRAYPINK,   // super
        TOK_WHITEBLUE,  // this
        TOK_MAGENTA,    // new

        // Exception handling
        TOK_BLUEROSE,   // try
        TOK_PURPLE,     // catch
        TOK_TEAL,       // finally
        TOK_GREENBLUE,  // throw
        TOK_REDPINK,    // throws

        // Misc
        TOK_RUBY,       // import
        TOK_OLIVE,      // package
        TOK_BLACK,      // const
        TOK_IVORY,      // native
        TOK_PINKGOLD,   // strictfp
        TOK_BLUEBLACK,  // synchronized
        TOK_GOLDBLUE,   // transient
        TOK_GREENRED,   // volatile
        TOK_WHITEBLACK, // _
        TOK_SAPPHIRE,   // instanceof
        TOK_BLUE,       // assert

        // Builtins
        TOK_PRINT,
        TOK_INPUT,      // scarletblue

        // Operators
        TOK_PLUS, TOK_MINUS, TOK_MUL, TOK_DIV, TOK_MOD,
        TOK_ASSIGN, TOK_PLUSEQ, TOK_MINUSEQ, TOK_MULEQ, TOK_DIVEQ,
        TOK_INC, TOK_DEC,

        // Comparison
        TOK_EQ, TOK_NEQ, TOK_LT, TOK_GT, TOK_LE, TOK_GE,

        // Logical
        TOK_AND, TOK_OR, TOK_NOT,

        // Symbols
        TOK_LPAREN, TOK_RPAREN,
        TOK_LBRACE, TOK_RBRACE,
        TOK_LBRACKET, TOK_RBRACKET,
        TOK_SEMICOLON, TOK_COLON, TOK_COMMA, TOK_DOT,

        TOK_EOF
    }

    // Token display names
    static final Map<TokenType, String> TOK_NAME = new LinkedHashMap<>();
    static {
        TOK_NAME.put(TokenType.TOK_INT_LIT,    "INT_LIT");
        TOK_NAME.put(TokenType.TOK_FLOAT_LIT,  "FLOAT_LIT");
        TOK_NAME.put(TokenType.TOK_STR_LIT,    "STR_LIT");
        TOK_NAME.put(TokenType.TOK_IDENT,      "IDENT");
        TOK_NAME.put(TokenType.TOK_CRIMSON,    "crimson(int)");
        TOK_NAME.put(TokenType.TOK_AMBER,      "amber(float)");
        TOK_NAME.put(TokenType.TOK_GREEN,      "green(boolean)");
        TOK_NAME.put(TokenType.TOK_ORANGE,     "orange(byte)");
        TOK_NAME.put(TokenType.TOK_BROWN,      "brown(char)");
        TOK_NAME.put(TokenType.TOK_SILVER,     "silver(double)");
        TOK_NAME.put(TokenType.TOK_COBALT,     "cobalt(long)");
        TOK_NAME.put(TokenType.TOK_REDBLUE,    "redblue(short)");
        TOK_NAME.put(TokenType.TOK_GRAYBLUE,   "grayblue(var)");
        TOK_NAME.put(TokenType.TOK_ROSE,       "rose(if)");
        TOK_NAME.put(TokenType.TOK_LIME,       "lime(else)");
        TOK_NAME.put(TokenType.TOK_BLUEBLUE,   "blueblue(while)");
        TOK_NAME.put(TokenType.TOK_NAVY,       "navy(for)");
        TOK_NAME.put(TokenType.TOK_GOLD,       "gold(do)");
        TOK_NAME.put(TokenType.TOK_YELLOW,     "yellow(break)");
        TOK_NAME.put(TokenType.TOK_CYAN,       "cyan(continue)");
        TOK_NAME.put(TokenType.TOK_REDGOLD,    "redgold(switch)");
        TOK_NAME.put(TokenType.TOK_PINK,       "pink(case)");
        TOK_NAME.put(TokenType.TOK_GRAY,       "gray(default)");
        TOK_NAME.put(TokenType.TOK_BLUEGREEN,  "bluegreen(return)");
        TOK_NAME.put(TokenType.TOK_MAROON,     "maroon(goto)");
        TOK_NAME.put(TokenType.TOK_WHITE,      "white(class)");
        TOK_NAME.put(TokenType.TOK_EMERALD,    "emerald(public)");
        TOK_NAME.put(TokenType.TOK_SCARLET,    "scarlet(private)");
        TOK_NAME.put(TokenType.TOK_LAVENDER,   "lavender(protected)");
        TOK_NAME.put(TokenType.TOK_BLACKWHITE, "blackwhite(static)");
        TOK_NAME.put(TokenType.TOK_BLACKBLUE,  "blackblue(void)");
        TOK_NAME.put(TokenType.TOK_CORAL,      "coral(final)");
        TOK_NAME.put(TokenType.TOK_INDIGO,     "indigo(extends)");
        TOK_NAME.put(TokenType.TOK_JADE,       "jade(implements)");
        TOK_NAME.put(TokenType.TOK_AZURE,      "azure(interface)");
        TOK_NAME.put(TokenType.TOK_VIOLET,     "violet(enum)");
        TOK_NAME.put(TokenType.TOK_GRAYPINK,   "graypink(super)");
        TOK_NAME.put(TokenType.TOK_WHITEBLUE,  "whiteblue(this)");
        TOK_NAME.put(TokenType.TOK_MAGENTA,    "magenta(new)");
        TOK_NAME.put(TokenType.TOK_BLUEROSE,   "bluerose(try)");
        TOK_NAME.put(TokenType.TOK_PURPLE,     "purple(catch)");
        TOK_NAME.put(TokenType.TOK_TEAL,       "teal(finally)");
        TOK_NAME.put(TokenType.TOK_GREENBLUE,  "greenblue(throw)");
        TOK_NAME.put(TokenType.TOK_REDPINK,    "redpink(throws)");
        TOK_NAME.put(TokenType.TOK_RUBY,       "ruby(import)");
        TOK_NAME.put(TokenType.TOK_OLIVE,      "olive(package)");
        TOK_NAME.put(TokenType.TOK_BLACK,      "black(const)");
        TOK_NAME.put(TokenType.TOK_IVORY,      "ivory(native)");
        TOK_NAME.put(TokenType.TOK_PINKGOLD,   "pinkgold(strictfp)");
        TOK_NAME.put(TokenType.TOK_BLUEBLACK,  "blueblack(synchronized)");
        TOK_NAME.put(TokenType.TOK_GOLDBLUE,   "goldblue(transient)");
        TOK_NAME.put(TokenType.TOK_GREENRED,   "greenred(volatile)");
        TOK_NAME.put(TokenType.TOK_WHITEBLACK, "whiteblack(_)");
        TOK_NAME.put(TokenType.TOK_SAPPHIRE,   "sapphire(instanceof)");
        TOK_NAME.put(TokenType.TOK_BLUE,       "blue(assert)");
        TOK_NAME.put(TokenType.TOK_PRINT,      "print");
        TOK_NAME.put(TokenType.TOK_INPUT,      "scarletblue(input)");
        TOK_NAME.put(TokenType.TOK_PLUS,       "+");
        TOK_NAME.put(TokenType.TOK_MINUS,      "-");
        TOK_NAME.put(TokenType.TOK_MUL,        "*");
        TOK_NAME.put(TokenType.TOK_DIV,        "/");
        TOK_NAME.put(TokenType.TOK_MOD,        "%");
        TOK_NAME.put(TokenType.TOK_ASSIGN,     "=");
        TOK_NAME.put(TokenType.TOK_PLUSEQ,     "+=");
        TOK_NAME.put(TokenType.TOK_MINUSEQ,    "-=");
        TOK_NAME.put(TokenType.TOK_MULEQ,      "*=");
        TOK_NAME.put(TokenType.TOK_DIVEQ,      "/=");
        TOK_NAME.put(TokenType.TOK_INC,        "++");
        TOK_NAME.put(TokenType.TOK_DEC,        "--");
        TOK_NAME.put(TokenType.TOK_EQ,         "==");
        TOK_NAME.put(TokenType.TOK_NEQ,        "!=");
        TOK_NAME.put(TokenType.TOK_LT,         "<");
        TOK_NAME.put(TokenType.TOK_GT,         ">");
        TOK_NAME.put(TokenType.TOK_LE,         "<=");
        TOK_NAME.put(TokenType.TOK_GE,         ">=");
        TOK_NAME.put(TokenType.TOK_AND,        "&&");
        TOK_NAME.put(TokenType.TOK_OR,         "||");
        TOK_NAME.put(TokenType.TOK_NOT,        "!");
        TOK_NAME.put(TokenType.TOK_LPAREN,     "(");
        TOK_NAME.put(TokenType.TOK_RPAREN,     ")");
        TOK_NAME.put(TokenType.TOK_LBRACE,     "{");
        TOK_NAME.put(TokenType.TOK_RBRACE,     "}");
        TOK_NAME.put(TokenType.TOK_LBRACKET,   "[");
        TOK_NAME.put(TokenType.TOK_RBRACKET,   "]");
        TOK_NAME.put(TokenType.TOK_SEMICOLON,  ";");
        TOK_NAME.put(TokenType.TOK_COLON,      ":");
        TOK_NAME.put(TokenType.TOK_COMMA,      ",");
        TOK_NAME.put(TokenType.TOK_DOT,        ".");
        TOK_NAME.put(TokenType.TOK_EOF,        "EOF");
    }

    // ============================================================
    // TOKEN CLASS
    // ============================================================
    static class Token {
        TokenType type;
        String    value;
        int       line;

        Token(TokenType type, String value, int line) {
            this.type  = type;
            this.value = value;
            this.line  = line;
        }
    }

    // ============================================================
    // KEYWORD TABLE  (52 color keywords + 2 builtins)
    // ============================================================
    static class Keyword {
        String    word;
        TokenType type;
        String    javaEq;
        Keyword(String w, TokenType t, String j) { word=w; type=t; javaEq=j; }
    }

    static final List<Keyword> KEYWORDS = Arrays.asList(
        // Types
        new Keyword("crimson",    TokenType.TOK_CRIMSON,    "int"),
        new Keyword("amber",      TokenType.TOK_AMBER,      "float"),
        new Keyword("green",      TokenType.TOK_GREEN,      "boolean"),
        new Keyword("orange",     TokenType.TOK_ORANGE,     "byte"),
        new Keyword("brown",      TokenType.TOK_BROWN,      "char"),
        new Keyword("silver",     TokenType.TOK_SILVER,     "double"),
        new Keyword("cobalt",     TokenType.TOK_COBALT,     "long"),
        new Keyword("redblue",    TokenType.TOK_REDBLUE,    "short"),
        new Keyword("grayblue",   TokenType.TOK_GRAYBLUE,   "var"),
        // Control
        new Keyword("rose",       TokenType.TOK_ROSE,       "if"),
        new Keyword("lime",       TokenType.TOK_LIME,       "else"),
        new Keyword("blueblue",   TokenType.TOK_BLUEBLUE,   "while"),
        new Keyword("navy",       TokenType.TOK_NAVY,       "for"),
        new Keyword("gold",       TokenType.TOK_GOLD,       "do"),
        new Keyword("yellow",     TokenType.TOK_YELLOW,     "break"),
        new Keyword("cyan",       TokenType.TOK_CYAN,       "continue"),
        new Keyword("redgold",    TokenType.TOK_REDGOLD,    "switch"),
        new Keyword("pink",       TokenType.TOK_PINK,       "case"),
        new Keyword("gray",       TokenType.TOK_GRAY,       "default"),
        new Keyword("bluegreen",  TokenType.TOK_BLUEGREEN,  "return"),
        new Keyword("maroon",     TokenType.TOK_MAROON,     "goto"),
        // OOP
        new Keyword("white",      TokenType.TOK_WHITE,      "class"),
        new Keyword("emerald",    TokenType.TOK_EMERALD,    "public"),
        new Keyword("scarlet",    TokenType.TOK_SCARLET,    "private"),
        new Keyword("lavender",   TokenType.TOK_LAVENDER,   "protected"),
        new Keyword("blackwhite", TokenType.TOK_BLACKWHITE, "static"),
        new Keyword("blackblue",  TokenType.TOK_BLACKBLUE,  "void"),
        new Keyword("coral",      TokenType.TOK_CORAL,      "final"),
        new Keyword("indigo",     TokenType.TOK_INDIGO,     "extends"),
        new Keyword("jade",       TokenType.TOK_JADE,       "implements"),
        new Keyword("azure",      TokenType.TOK_AZURE,      "interface"),
        new Keyword("violet",     TokenType.TOK_VIOLET,     "enum"),
        new Keyword("graypink",   TokenType.TOK_GRAYPINK,   "super"),
        new Keyword("whiteblue",  TokenType.TOK_WHITEBLUE,  "this"),
        new Keyword("magenta",    TokenType.TOK_MAGENTA,    "new"),
        // Exception
        new Keyword("bluerose",   TokenType.TOK_BLUEROSE,   "try"),
        new Keyword("purple",     TokenType.TOK_PURPLE,     "catch"),
        new Keyword("teal",       TokenType.TOK_TEAL,       "finally"),
        new Keyword("greenblue",  TokenType.TOK_GREENBLUE,  "throw"),
        new Keyword("redpink",    TokenType.TOK_REDPINK,    "throws"),
        // Misc
        new Keyword("ruby",       TokenType.TOK_RUBY,       "import"),
        new Keyword("olive",      TokenType.TOK_OLIVE,      "package"),
        new Keyword("black",      TokenType.TOK_BLACK,      "const"),
        new Keyword("ivory",      TokenType.TOK_IVORY,      "native"),
        new Keyword("pinkgold",   TokenType.TOK_PINKGOLD,   "strictfp"),
        new Keyword("blueblack",  TokenType.TOK_BLUEBLACK,  "synchronized"),
        new Keyword("goldblue",   TokenType.TOK_GOLDBLUE,   "transient"),
        new Keyword("greenred",   TokenType.TOK_GREENRED,   "volatile"),
        new Keyword("whiteblack", TokenType.TOK_WHITEBLACK, "_"),
        new Keyword("sapphire",   TokenType.TOK_SAPPHIRE,   "instanceof"),
        new Keyword("blue",       TokenType.TOK_BLUE,       "assert"),
        // Builtins
        new Keyword("print",       TokenType.TOK_PRINT,  "System.out.println"),
        new Keyword("scarletblue", TokenType.TOK_INPUT,  "Scanner.nextInt()")
    );

    static final Map<String, Keyword> KW_MAP = new HashMap<>();
    static {
        for (Keyword k : KEYWORDS) KW_MAP.put(k.word, k);
    }

    // ============================================================
    // SYMBOL TABLE
    // ============================================================
    static class Symbol {
        String  name;
        String  type;
        boolean isConst;
        Symbol(String n, String t, boolean c) { name=n; type=t; isConst=c; }
    }

    static final List<Symbol> symTable = new ArrayList<>();

    static void declareVar(String name, String type, boolean isConst) {
        for (Symbol s : symTable) {
            if (s.name.equals(name)) {
                if (isConst && s.isConst) {
                    System.out.println("SEMANTIC ERROR: '" + name +
                        "' already declared and is coral(final)");
                    System.exit(1);
                }
                return;
            }
        }
        symTable.add(new Symbol(name, type, isConst));
    }

    static boolean varDeclared(String name) {
        for (Symbol s : symTable) if (s.name.equals(name)) return true;
        return false;
    }

    static String varType(String name) {
        for (Symbol s : symTable) if (s.name.equals(name)) return s.type;
        return "unknown";
    }

    static void checkDeclared(String name, int line) {
        if (!varDeclared(name)) {
            System.out.println("SEMANTIC ERROR line " + line + ": '" + name + "' not declared");
            System.exit(1);
        }
    }

    static void printSymtab() {
        System.out.println("\n--- SYMBOL TABLE ---");
        System.out.printf("%-4s %-20s %-10s %-8s%n", "ID", "Variable", "Type", "Const?");
        System.out.println("--------------------------------------------");
        for (int i = 0; i < symTable.size(); i++) {
            Symbol s = symTable.get(i);
            System.out.printf("%-4d %-20s %-10s %-8s%n",
                i + 1, s.name, s.type, s.isConst ? "yes" : "no");
        }
    }

    // ============================================================
    // INTERMEDIATE CODE (TAC)
    // ============================================================
    static class TAC {
        String op, arg1, arg2, result;
        TAC(String op, String a1, String a2, String res) {
            this.op=op; this.arg1=a1; this.arg2=a2; this.result=res;
        }
    }

    static final List<TAC> ic = new ArrayList<>();
    static int tmpNum = 0;
    static int lblNum = 0;

    static String newTemp()  { return "t" + tmpNum++; }
    static String newLabel() { return "L" + lblNum++; }

    static void emit(String op, String a1, String a2, String res) {
        if (ic.size() >= 2047) {
            System.out.println("ERROR: too many instructions!");
            System.exit(1);
        }
        ic.add(new TAC(op, a1, a2, res));
    }

    static void printIC() {
        System.out.println("\n--- INTERMEDIATE CODE (Three Address Code) ---");
        System.out.printf("%-5s %-12s %-15s %-15s %-15s%n",
            "No.", "OP", "ARG1", "ARG2", "RESULT");
        System.out.println("--------------------------------------------------------------");
        for (int i = 0; i < ic.size(); i++) {
            TAC t = ic.get(i);
            if (t.op.equals("LABEL"))
                System.out.println(t.result + ":");
            else
                System.out.printf("%-5d %-12s %-15s %-15s %-15s%n",
                    i + 1, t.op, t.arg1, t.arg2, t.result);
        }
    }

    // ============================================================
    // LEXER
    // ============================================================
    static String   source  = "";
    static int      srcPos  = 0;
    static int      srcLine = 1;
    static List<Token> tokens   = new ArrayList<>();
    static int      tokPos  = 0;

    static void tokenize() {
        while (srcPos < source.length() && tokens.size() < 1020) {
            char c = source.charAt(srcPos);

            if (c == '\n') { srcLine++; srcPos++; continue; }
            if (Character.isWhitespace(c)) { srcPos++; continue; }

            // Skip // comments
            if (c == '/' && srcPos + 1 < source.length() && source.charAt(srcPos+1) == '/') {
                while (srcPos < source.length() && source.charAt(srcPos) != '\n') srcPos++;
                continue;
            }
            // Skip ## comments
            if (c == '#' && srcPos + 1 < source.length() && source.charAt(srcPos+1) == '#') {
                while (srcPos < source.length() && source.charAt(srcPos) != '\n') srcPos++;
                continue;
            }

            int    tokLine = srcLine;
            String tokVal  = "";
            TokenType tokType;

            // String literal
            if (c == '"') {
                srcPos++;
                StringBuilder sb = new StringBuilder();
                while (srcPos < source.length() &&
                       source.charAt(srcPos) != '"' &&
                       source.charAt(srcPos) != '\n') {
                    if (sb.length() < 125) sb.append(source.charAt(srcPos));
                    srcPos++;
                }
                if (srcPos < source.length() && source.charAt(srcPos) == '"') srcPos++;
                tokens.add(new Token(TokenType.TOK_STR_LIT, sb.toString(), tokLine));
                continue;
            }

            // Number (int or float)
            if (Character.isDigit(c)) {
                StringBuilder sb = new StringBuilder();
                boolean isFlt = false;
                while (srcPos < source.length() &&
                       (Character.isDigit(source.charAt(srcPos)) || source.charAt(srcPos) == '.')) {
                    if (source.charAt(srcPos) == '.') isFlt = true;
                    sb.append(source.charAt(srcPos++));
                }
                tokens.add(new Token(
                    isFlt ? TokenType.TOK_FLOAT_LIT : TokenType.TOK_INT_LIT,
                    sb.toString(), tokLine));
                continue;
            }

            // Identifier or keyword
            if (Character.isLetter(c) || c == '_') {
                StringBuilder sb = new StringBuilder();
                while (srcPos < source.length() &&
                       (Character.isLetterOrDigit(source.charAt(srcPos)) ||
                        source.charAt(srcPos) == '_')) {
                    sb.append(source.charAt(srcPos++));
                }
                String word = sb.toString();
                Keyword kw = KW_MAP.get(word);
                tokens.add(new Token(
                    kw != null ? kw.type : TokenType.TOK_IDENT,
                    word, tokLine));
                continue;
            }

            // Operators and symbols
            srcPos++;
            char n = (srcPos < source.length()) ? source.charAt(srcPos) : 0;

            if      (c=='+' && n=='+') { srcPos++; tokType=TokenType.TOK_INC;     tokVal="++"; }
            else if (c=='-' && n=='-') { srcPos++; tokType=TokenType.TOK_DEC;     tokVal="--"; }
            else if (c=='+' && n=='=') { srcPos++; tokType=TokenType.TOK_PLUSEQ;  tokVal="+="; }
            else if (c=='-' && n=='=') { srcPos++; tokType=TokenType.TOK_MINUSEQ; tokVal="-="; }
            else if (c=='*' && n=='=') { srcPos++; tokType=TokenType.TOK_MULEQ;   tokVal="*="; }
            else if (c=='/' && n=='=') { srcPos++; tokType=TokenType.TOK_DIVEQ;   tokVal="/="; }
            else if (c=='=' && n=='=') { srcPos++; tokType=TokenType.TOK_EQ;      tokVal="=="; }
            else if (c=='!' && n=='=') { srcPos++; tokType=TokenType.TOK_NEQ;     tokVal="!="; }
            else if (c=='<' && n=='=') { srcPos++; tokType=TokenType.TOK_LE;      tokVal="<="; }
            else if (c=='>' && n=='=') { srcPos++; tokType=TokenType.TOK_GE;      tokVal=">="; }
            else if (c=='&' && n=='&') { srcPos++; tokType=TokenType.TOK_AND;     tokVal="&&"; }
            else if (c=='|' && n=='|') { srcPos++; tokType=TokenType.TOK_OR;      tokVal="||"; }
            else if (c=='+') { tokType=TokenType.TOK_PLUS;     tokVal="+"; }
            else if (c=='-') { tokType=TokenType.TOK_MINUS;    tokVal="-"; }
            else if (c=='*') { tokType=TokenType.TOK_MUL;      tokVal="*"; }
            else if (c=='/') { tokType=TokenType.TOK_DIV;      tokVal="/"; }
            else if (c=='%') { tokType=TokenType.TOK_MOD;      tokVal="%"; }
            else if (c=='=') { tokType=TokenType.TOK_ASSIGN;   tokVal="="; }
            else if (c=='<') { tokType=TokenType.TOK_LT;       tokVal="<"; }
            else if (c=='>') { tokType=TokenType.TOK_GT;       tokVal=">"; }
            else if (c=='!') { tokType=TokenType.TOK_NOT;      tokVal="!"; }
            else if (c=='(') { tokType=TokenType.TOK_LPAREN;   tokVal="("; }
            else if (c==')') { tokType=TokenType.TOK_RPAREN;   tokVal=")"; }
            else if (c=='{') { tokType=TokenType.TOK_LBRACE;   tokVal="{"; }
            else if (c=='}') { tokType=TokenType.TOK_RBRACE;   tokVal="}"; }
            else if (c=='[') { tokType=TokenType.TOK_LBRACKET; tokVal="["; }
            else if (c==']') { tokType=TokenType.TOK_RBRACKET; tokVal="]"; }
            else if (c==';') { tokType=TokenType.TOK_SEMICOLON;tokVal=";"; }
            else if (c==':') { tokType=TokenType.TOK_COLON;    tokVal=":"; }
            else if (c==',') { tokType=TokenType.TOK_COMMA;    tokVal=","; }
            else if (c=='.') { tokType=TokenType.TOK_DOT;      tokVal="."; }
            else {
                System.out.println("LEXER ERROR line " + tokLine +
                    ": unknown character '" + c + "'");
                System.exit(1);
                return;
            }
            tokens.add(new Token(tokType, tokVal, tokLine));
        }
        tokens.add(new Token(TokenType.TOK_EOF, "EOF", srcLine));
    }

    static void printTokens() {
        System.out.println("\n--- TOKEN LIST ---");
        System.out.printf("%-6s %-28s %s%n", "Line", "Type", "Value");
        System.out.println("------------------------------------------------------");
        for (Token t : tokens)
            System.out.printf("%-6d %-28s %s%n",
                t.line, TOK_NAME.getOrDefault(t.type, t.type.name()), t.value);
    }

    // ============================================================
    // PARSER HELPERS
    // ============================================================
    static Token cur()     { return tokens.get(tokPos); }
    static Token nxt()     { return tokens.get(tokPos + 1); }
    static void  consume() { tokPos++; }

    static Token expect(TokenType tt) {
        if (tokens.get(tokPos).type != tt) {
            System.out.println("SYNTAX ERROR line " + tokens.get(tokPos).line +
                ": '" + TOK_NAME.getOrDefault(tt, tt.name()) +
                "' expected, got '" + tokens.get(tokPos).value + "'");
            System.exit(1);
        }
        return tokens.get(tokPos++);
    }

    static boolean isTypeKeyword(TokenType t) {
        return t == TokenType.TOK_CRIMSON  || t == TokenType.TOK_AMBER   ||
               t == TokenType.TOK_GREEN    || t == TokenType.TOK_ORANGE  ||
               t == TokenType.TOK_BROWN    || t == TokenType.TOK_SILVER  ||
               t == TokenType.TOK_COBALT   || t == TokenType.TOK_REDBLUE ||
               t == TokenType.TOK_GRAYBLUE || t == TokenType.TOK_BLACKBLUE;
    }

    static String typeStr(TokenType t) {
        if (t==TokenType.TOK_CRIMSON || t==TokenType.TOK_ORANGE ||
            t==TokenType.TOK_REDBLUE || t==TokenType.TOK_COBALT)  return "int";
        if (t==TokenType.TOK_AMBER   || t==TokenType.TOK_SILVER)   return "float";
        if (t==TokenType.TOK_GREEN)    return "bool";
        if (t==TokenType.TOK_BROWN)    return "char";
        if (t==TokenType.TOK_BLACKBLUE)return "void";
        if (t==TokenType.TOK_GRAYBLUE) return "var";
        return "int";
    }

    // ============================================================
    // EXPRESSION PARSERS
    // ============================================================
    static String[] parseExprOut = new String[1];  // out-param helper

    // parse_primary
    static String parsePrimary() {
        if (cur().type == TokenType.TOK_INT_LIT || cur().type == TokenType.TOK_FLOAT_LIT) {
            String v = cur().value; consume(); return v;
        }
        if (cur().type == TokenType.TOK_IDENT) {
            checkDeclared(cur().value, cur().line);
            String v = cur().value; consume(); return v;
        }
        if (cur().type == TokenType.TOK_LPAREN) {
            consume();
            String v = parseExpr();
            expect(TokenType.TOK_RPAREN);
            return v;
        }
        System.out.println("SYNTAX ERROR line " + cur().line +
            ": expected a value, got '" + cur().value + "'");
        System.exit(1);
        return "";
    }

    static String parseUnary() {
        if (cur().type == TokenType.TOK_MINUS) {
            consume();
            String a   = parsePrimary();
            String tmp = newTemp();
            emit("NEG", a, "", tmp);
            return tmp;
        }
        if (cur().type == TokenType.TOK_NOT) {
            consume();
            String a   = parsePrimary();
            String tmp = newTemp();
            emit("NOT", a, "", tmp);
            return tmp;
        }
        if (cur().type == TokenType.TOK_INC) {
            consume();
            checkDeclared(cur().value, cur().line);
            String v = cur().value; consume();
            emit("+", v, "1", v);
            return v;
        }
        if (cur().type == TokenType.TOK_DEC) {
            consume();
            checkDeclared(cur().value, cur().line);
            String v = cur().value; consume();
            emit("-", v, "1", v);
            return v;
        }
        String out = parsePrimary();
        if (cur().type == TokenType.TOK_INC) {
            consume();
            String tmp = newTemp();
            emit("=", out, "", tmp);
            emit("+", out, "1", out);
        } else if (cur().type == TokenType.TOK_DEC) {
            consume();
            String tmp = newTemp();
            emit("=", out, "", tmp);
            emit("-", out, "1", out);
        }
        return out;
    }

    static String parseMulDiv() {
        String out = parseUnary();
        while (cur().type == TokenType.TOK_MUL ||
               cur().type == TokenType.TOK_DIV ||
               cur().type == TokenType.TOK_MOD) {
            String op  = cur().value; consume();
            String rhs = parseUnary();
            String tmp = newTemp();
            emit(op, out, rhs, tmp);
            out = tmp;
        }
        return out;
    }

    static String parseAddSub() {
        String out = parseMulDiv();
        while (cur().type == TokenType.TOK_PLUS || cur().type == TokenType.TOK_MINUS) {
            String op  = cur().value; consume();
            String rhs = parseMulDiv();
            String tmp = newTemp();
            emit(op, out, rhs, tmp);
            out = tmp;
        }
        return out;
    }

    static String parseCompare() {
        String out = parseAddSub();
        while (cur().type == TokenType.TOK_EQ  || cur().type == TokenType.TOK_NEQ ||
               cur().type == TokenType.TOK_LT  || cur().type == TokenType.TOK_GT  ||
               cur().type == TokenType.TOK_LE  || cur().type == TokenType.TOK_GE) {
            String op  = cur().value; consume();
            String rhs = parseAddSub();
            String tmp = newTemp();
            emit(op, out, rhs, tmp);
            out = tmp;
        }
        return out;
    }

    static String parseLogical() {
        String out = parseCompare();
        while (cur().type == TokenType.TOK_AND || cur().type == TokenType.TOK_OR) {
            String op  = cur().value; consume();
            String rhs = parseCompare();
            String tmp = newTemp();
            emit(op, out, rhs, tmp);
            out = tmp;
        }
        return out;
    }

    static String parseExpr() { return parseLogical(); }

    // ============================================================
    // STATEMENT PARSERS
    // ============================================================

    // crimson x = 5;
    static void parseDecl(boolean isConst) {
        TokenType ttype = cur().type;
        String    ts    = typeStr(ttype);
        consume();

        Token id = expect(TokenType.TOK_IDENT);
        declareVar(id.value, ts, isConst);

        if (cur().type == TokenType.TOK_ASSIGN) {
            consume();
            String rhs = parseExpr();
            emit("=", rhs, "", id.value);
        }
        expect(TokenType.TOK_SEMICOLON);
    }

    // x = expr;  x += expr;  x++;
    static void parseAssignStmt() {
        Token id = expect(TokenType.TOK_IDENT);
        checkDeclared(id.value, id.line);

        TokenType t = cur().type;
        if (t == TokenType.TOK_ASSIGN) {
            consume(); String rhs = parseExpr();
            emit("=", rhs, "", id.value);
        } else if (t == TokenType.TOK_PLUSEQ) {
            consume(); String rhs = parseExpr();
            String tmp = newTemp(); emit("+", id.value, rhs, tmp); emit("=", tmp, "", id.value);
        } else if (t == TokenType.TOK_MINUSEQ) {
            consume(); String rhs = parseExpr();
            String tmp = newTemp(); emit("-", id.value, rhs, tmp); emit("=", tmp, "", id.value);
        } else if (t == TokenType.TOK_MULEQ) {
            consume(); String rhs = parseExpr();
            String tmp = newTemp(); emit("*", id.value, rhs, tmp); emit("=", tmp, "", id.value);
        } else if (t == TokenType.TOK_DIVEQ) {
            consume(); String rhs = parseExpr();
            String tmp = newTemp(); emit("/", id.value, rhs, tmp); emit("=", tmp, "", id.value);
        } else if (t == TokenType.TOK_INC) {
            consume(); emit("+", id.value, "1", id.value);
        } else if (t == TokenType.TOK_DEC) {
            consume(); emit("-", id.value, "1", id.value);
        } else {
            System.out.println("SYNTAX ERROR line " + cur().line +
                ": expected assignment operator, got '" + cur().value + "'");
            System.exit(1);
        }
        expect(TokenType.TOK_SEMICOLON);
    }

    // print(x);
    static void parsePrint() {
        expect(TokenType.TOK_PRINT);
        expect(TokenType.TOK_LPAREN);
        String val;
        if (cur().type == TokenType.TOK_IDENT) {
            checkDeclared(cur().value, cur().line);
            val = cur().value; consume();
        } else {
            val = parseExpr();
        }
        expect(TokenType.TOK_RPAREN);
        expect(TokenType.TOK_SEMICOLON);
        emit("PRINT", val, "", "");
    }

    // scarletblue(var, "prompt");
    static void parseInput() {
        expect(TokenType.TOK_INPUT);
        expect(TokenType.TOK_LPAREN);
        Token  id     = expect(TokenType.TOK_IDENT);
        checkDeclared(id.value, id.line);
        String prompt = "";
        if (cur().type == TokenType.TOK_COMMA) {
            consume();
            if (cur().type == TokenType.TOK_STR_LIT) {
                prompt = cur().value; consume();
            } else {
                System.out.println("SYNTAX ERROR line " + cur().line +
                    ": string prompt expected after comma");
                System.exit(1);
            }
        }
        expect(TokenType.TOK_RPAREN);
        expect(TokenType.TOK_SEMICOLON);
        emit("INPUT", id.value, prompt, id.value);
    }

    // rose (cond) { } lime { }
    static void parseIf() {
        expect(TokenType.TOK_ROSE);
        expect(TokenType.TOK_LPAREN);
        String cond    = parseExpr();
        expect(TokenType.TOK_RPAREN);
        String lblElse = newLabel();
        String lblEnd  = newLabel();
        emit("IFFALSE", cond, "", lblElse);
        parseBlock();
        if (cur().type == TokenType.TOK_LIME) {
            consume();
            emit("GOTO", "", "", lblEnd);
            emit("LABEL", "", "", lblElse);
            parseBlock();
            emit("LABEL", "", "", lblEnd);
        } else {
            emit("LABEL", "", "", lblElse);
        }
    }

    // blueblue (cond) { }
    static void parseWhile() {
        expect(TokenType.TOK_BLUEBLUE);
        String lblStart = newLabel();
        String lblEnd   = newLabel();
        emit("LABEL", "", "", lblStart);
        expect(TokenType.TOK_LPAREN);
        String cond = parseExpr();
        expect(TokenType.TOK_RPAREN);
        emit("IFFALSE", cond, "", lblEnd);
        parseBlock();
        emit("GOTO", "", "", lblStart);
        emit("LABEL", "", "", lblEnd);
    }

    // navy (init; cond; update) { }
    static void parseFor() {
        expect(TokenType.TOK_NAVY);
        expect(TokenType.TOK_LPAREN);

        if (isTypeKeyword(cur().type))
            parseDecl(false);
        else
            parseAssignStmt();

        String lblStart = newLabel();
        String lblEnd   = newLabel();
        emit("LABEL", "", "", lblStart);

        String cond = parseExpr();
        expect(TokenType.TOK_SEMICOLON);
        emit("IFFALSE", cond, "", lblEnd);

        // Save update token position, skip past it
        int upStart = tokPos;
        int depth   = 0;
        while (cur().type != TokenType.TOK_EOF) {
            if (cur().type == TokenType.TOK_LPAREN)  depth++;
            if (cur().type == TokenType.TOK_RPAREN && depth == 0) break;
            if (cur().type == TokenType.TOK_RPAREN)  depth--;
            consume();
        }
        int upEnd = tokPos;
        expect(TokenType.TOK_RPAREN);

        parseBlock();

        // Emit update by replaying token position
        int saved = tokPos;
        tokPos = upStart;
        tokens.set(upEnd, new Token(TokenType.TOK_SEMICOLON, ";", tokens.get(upEnd).line));
        parseAssignStmt();
        tokPos = saved;

        emit("GOTO", "", "", lblStart);
        emit("LABEL", "", "", lblEnd);
    }

    // gold { } blueblue (cond);
    static void parseDoWhile() {
        expect(TokenType.TOK_GOLD);
        String lblStart = newLabel();
        emit("LABEL", "", "", lblStart);
        parseBlock();
        expect(TokenType.TOK_BLUEBLUE);
        expect(TokenType.TOK_LPAREN);
        String cond = parseExpr();
        expect(TokenType.TOK_RPAREN);
        expect(TokenType.TOK_SEMICOLON);
        emit("IFTRUE", cond, "", lblStart);
    }

    // redgold (expr) { pink val: ... gray: ... }
    static void parseSwitch() {
        expect(TokenType.TOK_REDGOLD);
        expect(TokenType.TOK_LPAREN);
        String val = parseExpr();
        expect(TokenType.TOK_RPAREN);
        expect(TokenType.TOK_LBRACE);
        String lblEnd = newLabel();

        while (cur().type != TokenType.TOK_RBRACE && cur().type != TokenType.TOK_EOF) {
            if (cur().type == TokenType.TOK_PINK) {
                consume();
                String caseVal = cur().value; consume();
                expect(TokenType.TOK_COLON);
                String lblNext = newLabel();
                String cmpTmp  = newTemp();
                emit("==", val, caseVal, cmpTmp);
                emit("IFFALSE", cmpTmp, "", lblNext);
                while (cur().type != TokenType.TOK_PINK &&
                       cur().type != TokenType.TOK_GRAY &&
                       cur().type != TokenType.TOK_RBRACE &&
                       cur().type != TokenType.TOK_EOF) {
                    if (cur().type == TokenType.TOK_YELLOW) {
                        consume(); expect(TokenType.TOK_SEMICOLON);
                        emit("GOTO", "", "", lblEnd);
                    } else {
                        parseStmt();
                    }
                }
                emit("LABEL", "", "", lblNext);
            } else if (cur().type == TokenType.TOK_GRAY) {
                consume(); expect(TokenType.TOK_COLON);
                while (cur().type != TokenType.TOK_RBRACE && cur().type != TokenType.TOK_EOF) {
                    if (cur().type == TokenType.TOK_YELLOW) {
                        consume(); expect(TokenType.TOK_SEMICOLON); break;
                    }
                    parseStmt();
                }
            } else {
                System.out.println("SYNTAX ERROR line " + cur().line +
                    ": expected pink(case) or gray(default)");
                System.exit(1);
            }
        }
        expect(TokenType.TOK_RBRACE);
        emit("LABEL", "", "", lblEnd);
    }

    // bluegreen expr;
    static void parseReturn() {
        expect(TokenType.TOK_BLUEGREEN);
        String val = "";
        if (cur().type != TokenType.TOK_SEMICOLON)
            val = parseExpr();
        emit("RETURN", val, "", "");
        expect(TokenType.TOK_SEMICOLON);
    }

    static void parseStmt() {
        TokenType t = cur().type;

        if (isTypeKeyword(t)) {
            if (t == TokenType.TOK_CORAL) {
                consume();
                if (isTypeKeyword(cur().type)) parseDecl(true);
                else {
                    System.out.println("SYNTAX ERROR line " + cur().line +
                        ": expected type keyword after coral(final)");
                    System.exit(1);
                }
            } else {
                parseDecl(false);
            }
        }
        else if (t == TokenType.TOK_CORAL)      { consume(); parseDecl(true); }
        else if (t == TokenType.TOK_ROSE)        parseIf();
        else if (t == TokenType.TOK_BLUEBLUE)    parseWhile();
        else if (t == TokenType.TOK_NAVY)        parseFor();
        else if (t == TokenType.TOK_GOLD)        parseDoWhile();
        else if (t == TokenType.TOK_REDGOLD)     parseSwitch();
        else if (t == TokenType.TOK_PRINT)       parsePrint();
        else if (t == TokenType.TOK_INPUT)       parseInput();
        else if (t == TokenType.TOK_BLUEGREEN)   parseReturn();
        else if (t == TokenType.TOK_YELLOW) {
            consume(); expect(TokenType.TOK_SEMICOLON);
            emit("BREAK", "", "", "");
        }
        else if (t == TokenType.TOK_CYAN) {
            consume(); expect(TokenType.TOK_SEMICOLON);
            emit("CONTINUE", "", "", "");
        }
        else if (t == TokenType.TOK_IDENT)       parseAssignStmt();
        else {
            System.out.println("SYNTAX ERROR line " + cur().line +
                ": unexpected token '" + cur().value + "'");
            System.exit(1);
        }
    }

    static void parseBlock() {
        expect(TokenType.TOK_LBRACE);
        while (cur().type != TokenType.TOK_RBRACE && cur().type != TokenType.TOK_EOF)
            parseStmt();
        expect(TokenType.TOK_RBRACE);
    }

    // ============================================================
    // TAC EXECUTOR (Runtime)
    // ============================================================
    static Map<String, Float> rtVars = new LinkedHashMap<>();

    static float rtGet(String name) {
        return rtVars.getOrDefault(name, 0.0f);
    }

    static void rtSet(String name, float val) {
        rtVars.put(name, val);
    }

    static float resolve(String s) {
        if (s == null || s.isEmpty()) return 0.0f;
        int start = (s.charAt(0) == '-') ? 1 : 0;
        if (start >= s.length()) return 0.0f;
        boolean isNum = true;
        for (int j = start; j < s.length(); j++) {
            char ch = s.charAt(j);
            if (ch != '.' && !Character.isDigit(ch)) { isNum = false; break; }
        }
        return isNum ? Float.parseFloat(s) : rtGet(s);
    }

    static int findLabel(String lbl) {
        for (int i = 0; i < ic.size(); i++) {
            TAC ins = ic.get(i);
            if (ins.op.equals("LABEL") && ins.result.equals(lbl)) return i;
        }
        System.out.println("RUNTIME ERROR: label '" + lbl + "' not found");
        System.exit(1);
        return -1;
    }

    static Scanner scanner = new Scanner(System.in);

    static void executeIC() {
        int  pc    = 0;
        long steps = 0;

        System.out.println("\n--- PROGRAM OUTPUT ---");
        System.out.println("----------------------------------------------");

        while (pc < ic.size() && steps < 1_000_000L) {
            steps++;
            TAC ins = ic.get(pc);

            switch (ins.op) {
                case "LABEL": pc++; break;

                case "=":
                    rtSet(ins.result, resolve(ins.arg1)); pc++; break;

                case "+":
                    rtSet(ins.result, resolve(ins.arg1) + resolve(ins.arg2)); pc++; break;

                case "-":
                    rtSet(ins.result, resolve(ins.arg1) - resolve(ins.arg2)); pc++; break;

                case "*":
                    rtSet(ins.result, resolve(ins.arg1) * resolve(ins.arg2)); pc++; break;

                case "/": {
                    float b = resolve(ins.arg2);
                    if (b == 0.0f) { System.out.println("RUNTIME ERROR: division by zero!"); System.exit(1); }
                    rtSet(ins.result, resolve(ins.arg1) / b); pc++; break;
                }

                case "%": {
                    float b = resolve(ins.arg2);
                    if (b == 0.0f) { System.out.println("RUNTIME ERROR: modulo by zero!"); System.exit(1); }
                    rtSet(ins.result, (float)((int)resolve(ins.arg1) % (int)b)); pc++; break;
                }

                case "NEG":
                    rtSet(ins.result, -resolve(ins.arg1)); pc++; break;

                case "NOT":
                    rtSet(ins.result, (resolve(ins.arg1) == 0.0f) ? 1.0f : 0.0f); pc++; break;

                case "==":
                    rtSet(ins.result, (resolve(ins.arg1) == resolve(ins.arg2)) ? 1.0f : 0.0f); pc++; break;

                case "!=":
                    rtSet(ins.result, (resolve(ins.arg1) != resolve(ins.arg2)) ? 1.0f : 0.0f); pc++; break;

                case "<":
                    rtSet(ins.result, (resolve(ins.arg1) <  resolve(ins.arg2)) ? 1.0f : 0.0f); pc++; break;

                case ">":
                    rtSet(ins.result, (resolve(ins.arg1) >  resolve(ins.arg2)) ? 1.0f : 0.0f); pc++; break;

                case "<=":
                    rtSet(ins.result, (resolve(ins.arg1) <= resolve(ins.arg2)) ? 1.0f : 0.0f); pc++; break;

                case ">=":
                    rtSet(ins.result, (resolve(ins.arg1) >= resolve(ins.arg2)) ? 1.0f : 0.0f); pc++; break;

                case "&&": {
                    float a = resolve(ins.arg1), b = resolve(ins.arg2);
                    rtSet(ins.result, (a != 0.0f && b != 0.0f) ? 1.0f : 0.0f); pc++; break;
                }

                case "||": {
                    float a = resolve(ins.arg1), b = resolve(ins.arg2);
                    rtSet(ins.result, (a != 0.0f || b != 0.0f) ? 1.0f : 0.0f); pc++; break;
                }

                case "IFFALSE":
                    pc = (resolve(ins.arg1) == 0.0f) ? findLabel(ins.result) + 1 : pc + 1;
                    break;

                case "IFTRUE":
                    pc = (resolve(ins.arg1) != 0.0f) ? findLabel(ins.result) + 1 : pc + 1;
                    break;

                case "GOTO":
                    pc = findLabel(ins.result) + 1; break;

                case "PRINT": {
                    float res = resolve(ins.arg1);
                    if (res == (int) res)
                        System.out.println(ins.arg1 + " = " + (int) res);
                    else
                        System.out.printf("%s = %.4f%n", ins.arg1, res);
                    pc++; break;
                }

                case "INPUT": {
                    if (!ins.arg2.isEmpty())
                        System.out.print(ins.arg2 + ": ");
                    else
                        System.out.print("Enter value for '" + ins.result + "': ");
                    System.out.flush();
                    try {
                        String line = scanner.nextLine().trim();
                        rtSet(ins.result, Float.parseFloat(line));
                    } catch (Exception e) {
                        System.out.println("\nRUNTIME ERROR: please enter a valid number for '" +
                            ins.result + "'");
                        System.exit(1);
                    }
                    pc++; break;
                }

                case "RETURN": {
                    float res = resolve(ins.arg1);
                    if (!ins.arg1.isEmpty()) {
                        if (res == (int) res)
                            System.out.println("return: " + (int) res);
                        else
                            System.out.printf("return: %.4f%n", res);
                    }
                    pc = ic.size(); // end execution
                    break;
                }

                case "BREAK":
                case "CONTINUE":
                default:
                    pc++; break;
            }
        }

        System.out.println("----------------------------------------------");
        if (steps >= 1_000_000L)
            System.out.println("ERROR: too many steps - possible infinite loop!");
    }

    // ============================================================
    // KEYWORD REFERENCE TABLE
    // ============================================================
    static void printKeywordTable() {
        System.out.println("\n================================================");
        System.out.println("COLOR LANGUAGE - KEYWORD TABLE");
        System.out.println("================================================");
        System.out.printf("%-20s %-15s %s%n", "Color Keyword", "Java Keyword", "Meaning");
        System.out.println("------------------------------------------------------------");
        for (Keyword k : KEYWORDS) {
            System.out.printf("%-20s %-15s %s%n",
                k.word, k.javaEq, TOK_NAME.getOrDefault(k.type, k.type.name()));
        }
        System.out.println("------------------------------------------------------------");
        System.out.println("Total Keywords: 52 (+ print and scarletblue builtins)");
    }

    // ============================================================
    // MAIN
    // ============================================================
    public static void main(String[] args) throws IOException {
        System.out.println("\n================================================");
        System.out.println("  COLOR LANGUAGE COMPILER");
        System.out.println("  Java ke 52 Keywords - Color Names mein");
        System.out.println("================================================");
        System.out.println("\nType 'help' to see keyword table");
        System.out.println("Enter your Color Language code.");
        System.out.println("Type END on a new line when done:\n");

        StringBuilder sb      = new StringBuilder();
        boolean       showTab = false;
        BufferedReader br     = new BufferedReader(new InputStreamReader(System.in));
        String line;

        while ((line = br.readLine()) != null) {
            if (line.startsWith("END")) break;
            if (line.startsWith("help")) { showTab = true; continue; }
            if (sb.length() + line.length() >= 8180) { System.out.println("Input too long!"); break; }
            sb.append(line).append('\n');
        }

        source = sb.toString();

        if (showTab) printKeywordTable();

        if (source.trim().isEmpty()) {
            System.out.println("\nNo code found.");
            return;
        }

        System.out.println("\n================================================");
        System.out.println("SOURCE CODE:");
        System.out.println("================================================");
        System.out.println(source);

        // ---- PHASE 1: LEXICAL ANALYSIS ----
        System.out.println("================================================");
        System.out.println("PHASE 1: LEXICAL ANALYSIS (Tokenization)");
        System.out.println("================================================");
        tokenize();
        printTokens();
        System.out.println("\nTotal Tokens: " + tokens.size());

        // ---- PHASE 2: SYNTAX ANALYSIS ----
        System.out.println("\n================================================");
        System.out.println("PHASE 2: SYNTAX ANALYSIS (Parsing)");
        System.out.println("================================================");
        tokPos = 0;
        while (cur().type != TokenType.TOK_EOF)
            parseStmt();
        System.out.println("No syntax errors. Parse successful!");

        // ---- PHASE 3: SEMANTIC ANALYSIS ----
        System.out.println("\n================================================");
        System.out.println("PHASE 3: SEMANTIC ANALYSIS");
        System.out.println("================================================");
        printSymtab();
        System.out.println("All variables declared correctly.");

        // ---- PHASE 4: INTERMEDIATE CODE ----
        System.out.println("\n================================================");
        System.out.println("PHASE 4: INTERMEDIATE CODE GENERATION (TAC)");
        System.out.println("================================================");
        printIC();
        System.out.println("\nTotal Instructions: " + ic.size());

        // ---- PHASE 5: EXECUTION ----
        System.out.println("\n================================================");
        System.out.println("PHASE 5: PROGRAM EXECUTION");
        System.out.println("================================================");
        executeIC();

        System.out.println("\n================================================");
        System.out.println("Compilation and Execution Successful!");
        System.out.println("================================================");
    }
}
