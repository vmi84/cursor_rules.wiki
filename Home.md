Welcome to the cursor_rules wiki!

Since I can’t directly interact with your GitHub repository or execute commands on your machine, I’ll guide you through performing the steps yourself to add the `.cursorrules` template to `github.com/vmi84/cursor_rules` (noting your typo `cursor_rules` instead of `cursor-rules`, but I’ll assume you meant the latter as per earlier context) and create a commit tag `1.0`. I’ll provide exact commands and instructions based on the steps we’ve outlined, assuming you’re working on a Unix-based system (macOS/Linux) or can adapt for Windows (e.g., via Git Bash). As of April 6, 2025, 04:10 AM PDT, here’s how to do it:

---

### Step-by-Step Execution with Commit Tag 1.0

#### Step 1: Create the GitHub Repository (Already Done)
- You’ve confirmed the repo exists at `github.com/vmi84/cursor_rules`. I’ll assume it’s initialized with a README (standard GitHub default). If not, you’ll need to initialize it locally or via the GitHub UI before proceeding.

#### Step 2: Add the `.cursorrules` Template to the Repository
1. **Set Up a Local Working Directory**:
   - Create a temporary directory on your machine:
     ```bash
     mkdir temp-cursor-rules
     cd temp-cursor-rules
     ```

2. **Clone the Repository**:
   - Since the repo is new, clone it to your local machine:
     ```bash
     git clone https://github.com/vmi84/cursor_rules.git .
     ```
   - If you get an error (e.g., repo not found), double-check the URL. It should match exactly what you created (`cursor_rules` or `cursor-rules`). Adjust if needed (e.g., `https://github.com/vmi84/cursor-rules.git`).

3. **Create the `.cursorrules` File**:
   - In the cloned directory, create the `.cursorrules` file:
     ```bash
     nano .cursorrules
     ```
   - Paste the full ruleset below (this is the consolidated version with all 12 rules):
     ```
     # TypeScript Rules
     1. Always use explicit TypeScript types, never 'any'. Suggest interfaces for props and state in React components.

     # Modern Syntax
     2. Use async/await instead of .then() for promises. Avoid callbacks unless required by a library.

     # Error Handling
     3. For every API call, include try/catch blocks and log errors with console.error(). Return a structured error object { success: false, error: string }.

     # React Guidelines
     4. For React components, use functional components with hooks. Define props with an interface at the top. Export default at the bottom.
        Example:
        interface Props { name: string }
        const MyComponent = ({ name }: Props) => <div>{name}</div>
        export default MyComponent

     # Styling Standards
     5. Use Tailwind CSS classes for styling. Group related classes (e.g., layout, typography) on the same line. Avoid inline styles.
        @file ../tailwind.config.js

     # Deprecation Prevention
     6. Do not use class components or Redux with connect(). Use Redux Toolkit instead if state management is needed.

     # Testing Automation
     7. When writing a function, suggest a Jest test case with at least one happy path and one edge case. Place tests in __tests__ folder.
        Example: For add(a, b), test add(2, 3) === 5 and add(-1, 0) === -1.

     # Next.js Routing
     8. For page components, use App Router syntax. Place them in app/ directory with proper file naming (e.g., page.tsx, layout.tsx).

     # Edge Case Handling
     9. For form inputs, always check for null/undefined values and provide default fallbacks (e.g., empty string). Suggest validation with zod if applicable.

     # Verification
     10. After generating code, validate it against @file ../tsconfig.json and run 'npm test' if tests exist. Warn if rules are violated.

     # Agent Chat Logging
     11. For every interaction in Agent mode, append a summary of the chat (prompt and response) to a markdown file named 'agent_chat_history.md' in the project root. Format it with a timestamp, the prompt, and the response. Suggest this as a code block I can apply after each interaction.
         Example:
         ## 2025-04-06 03:53 AM PDT
         **Prompt**: Write a function to sum an array
         **Response**: ```typescript
         function sumArray(arr: number[]): number {
           return arr.reduce((sum, num) => sum + num, 0);
         }
         ```

     # Programming_Resources
     12. When generating code or answering questions related to Xcode or SwiftUI, reference best practices and documentation from the following resources. Use these to ensure idiomatic, efficient, and up-to-date solutions for iOS development:
         ## Xcode IDE Resources
         - Official Docs: developer.apple.com/documentation/xcode (setup, features, workflows)
         - GitHub Guides: github.com/search?q=xcode+documentation (community scripts/guides)
         - Kodeco iOS: www.kodeco.com/ios (tutorials, beginner to advanced)
         - NSHipster: nshipster.com/xcode/ (in-depth tips)
         - Stack Overflow: stackoverflow.com/questions/tagged/xcode (troubleshooting)
         - Apple Downloads: developer.apple.com/xcode/resources/ (tools, downloads)
         - SwiftLee Blog: www.avanderlee.com/xcode/ (optimization tips)
         - GitHub Topics: github.com/topics/xcode (curated projects)
         - AppCoda: www.appcoda.com/tag/xcode/ (beginner tutorials)
         - Xcode Tips: xcode.tips (short, actionable tricks)

         ## SwiftUI Resources
         - Official Docs: developer.apple.com/documentation/swiftui (tutorials, API reference)
         - Swift.org: swift.org/documentation/ (Swift language foundation)
         - GitHub Projects: github.com/topics/swiftui (open-source examples)
         - Hacking with Swift: www.hackingwithswift.com/swiftui (free tutorials, 100 Days course)
         - SwiftUI Lab: swiftui-lab.com (advanced animations, layouts)
         - Awesome SwiftUI: github.com/csxmli2016/Awesome-SwiftUI (curated resources)
         - Juanpe’s Repo: github.com/Juanpe/About-SwiftUI (aggregated info)
         - Kodeco Book: www.kodeco.com/books/swiftui-by-tutorials (comprehensive guide)
         - Stanford CS193p: cs193p.sites.stanford.edu/ (free iOS course)
         - Swift with Majid: swiftwithmajid.com/tag/swiftui/ (practical examples)
         - SwiftUI Hub: swiftuihub.com (community tutorials, snippets)
         - 100 Days of SwiftUI: www.hackingwithswift.com/100/swiftui (structured learning)

         Use these resources to inform responses, favoring official Apple documentation first, then reputable community sources like Hacking with Swift or Kodeco for practical examples. For SwiftUI, prioritize modern declarative syntax and Xcode integration tips from these references.
     ```
   - Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in `nano`).

4. **Stage and Commit the File**:
   - Add the file to Git and commit:
     ```bash
     git add .cursorrules
     git commit -m "Add initial .cursorrules template with 12 rules"
     ```

5. **Push to GitHub**:
   - Push the changes to the `main` branch:
     ```bash
     git push origin main
     ```
   - Authenticate if prompted (e.g., with a GitHub token or SSH key).

6. **Verify on GitHub**:
   - Visit `https://github.com/vmi84/cursor_rules` and confirm `.cursorrules` is in the repo root.

#### Step 3: Create and Push the `1.0` Tag
1. **Create the Tag Locally**:
   - Tag the current commit as `1.0` (using an annotated tag for metadata):
     ```bash
     git tag -a 1.0 -m "Initial release of .cursorrules template"
     ```

2. **Push the Tag to GitHub**:
   - Push the tag to the remote repo:
     ```bash
     git push origin 1.0
     ```
   - Alternatively, push all tags with `git push --tags`, but since this is the only tag, the specific command is cleaner.

3. **Verify the Tag**:
   - On GitHub, go to `https://github.com/vmi84/cursor_rules/tags` and check that `1.0` appears.
   - Locally, list tags to confirm:
     ```bash
     git tag
     # Should output: 1.0
     ```

#### Step 4: Implement the Template in a New Project
1. **Create a New Project Directory**:
   - Example:
     ```bash
     mkdir my-new-project
     cd my-new-project
     ```

2. **Fetch the `.cursorrules` File**:
   - Clone the repo temporarily and move the file:
     ```bash
     git clone https://github.com/vmi84/cursor_rules.git temp-cursor-rules
     mv temp-cursor-rules/.cursorrules .
     rm -rf temp-cursor-rules
     ```
   - Or download the tagged version directly:
     ```bash
     curl -O https://raw.githubusercontent.com/vmi84/cursor_rules/1.0/.cursorrules
     ```

3. **Verify the File**:
   - Check it’s in place:
     ```bash
     ls -a  # Should show .cursorrules
     cat .cursorrules  # Confirm contents match
     ```

#### Step 5: Open the Project in Cursor
1. **Launch Cursor**:
   - Open the project:
     ```bash
     cursor .  # If installed globally
     ```
   - Or via GUI: File > Open Folder > Select `my-new-project`.

2. **Confirm Rules Are Loaded**:
   - Cursor reads `.cursorrules` automatically from the project root.

#### Step 6: Test the Rules
1. **Test TypeScript/React**:
   - Create `Component.tsx`, use Compose (`Ctrl+K`), and prompt: “Write a React component.”
   - Expected:
     ```
     interface Props {
       name: string;
     }

     const MyComponent = ({ name }: Props) => {
       return <div className="text-lg font-bold">{name}</div>;
     };

     export default MyComponent;
     ```

2. **Test SwiftUI**:
   - Create `ContentView.swift`, use Agent mode (`Cmd+I`), and prompt: “Create a SwiftUI button.”
   - Expected:
     ```
     import SwiftUI

     struct ContentView: View {
         @State private var isTapped = false

         var body: some View {
             Button(action: {
                 withAnimation(.easeInOut(duration: 0.2)) {
                     isTapped.toggle()
                 }
             }) {
                 Text("Tap Me")
                     .font(.headline)
                     .padding()
                     .background(Color.blue)
                     .foregroundColor(.white)
                     .cornerRadius(10)
             }
             .scaleEffect(isTapped ? 0.95 : 1.0)
         }
     }
     ```

3. **Test Chat Logging**:
   - In Agent mode, ask: “Sum an array in TypeScript.”
   - Expected includes:
     ```
     function sumArray(arr: number[]): number {
       return arr.reduce((sum, num) => sum + num, 0);
     }

     To log this chat, append to 'agent_chat_history.md':
     ```markdown
     ## 2025-04-06 04:10 AM PDT
     **Prompt**: Sum an array in TypeScript
     **Response**: ```typescript
     function sumArray(arr: number[]): number {
       return arr.reduce((sum, num) => sum + num, 0);
     }
     ```
     ```
     ```

#### Step 7: Clean Up and Maintain
1. **Clean Up Local Temp Directory**:
   - Remove the temp directory:
     ```bash
     cd ..
     rm -rf temp-cursor-rules
     ```

2. **Update the Repo Later**:
   - Clone locally, edit `.cursorrules`, commit, and push:
     ```bash
     git clone https://github.com/vmi84/cursor_rules.git
     cd cursor_rules
     nano .cursorrules  # Edit as needed
     git add .cursorrules
     git commit -m "Update rules"
     git push origin main
     ```
   - Tag a new version (e.g., `1.1`):
     ```bash
     git tag -a 1.1 -m "Updated rules"
     git push origin 1.1
     ```

---

### Troubleshooting
- **Repo URL Issues**: If `cursor_rules` doesn’t work, try `cursor-rules` in the URL (`https://github.com/vmi84/cursor-rules.git`). GitHub is case-insensitive but underscore vs. dash matters.
- **Authentication**: If `git push` fails, ensure your GitHub credentials or SSH key are set up (`git config --global user.name` and `user.email` should be configured).
- **Tag Not Showing**: Verify with `git ls-remote --tags origin` to see if `1.0` is on the remote.

Your repo at `github.com/vmi84/cursor_rules` should now have the `.cursorrules` file tagged as `1.0`. Run these commands, and you’ll be set to use it in any project! Let me know if you need help with execution.