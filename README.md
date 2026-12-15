# Self-Checkout-System

A Java Swing application that simulates a supermarket self-checkout station, built on a hardware simulation library.

## What it does

The software controls a simulated `SelfCheckoutStation` (scanner, scales, coin and banknote slots, card reader, receipt printer, touch screen) through a touch-screen style GUI. Supported customer flows:

- Scan barcoded items, enter price lookup (PLU) codes, or look an item up by name.
- Place items in the bagging area, with weight checks, a weight discrepancy approval step, and handling for failed bagging.
- Use your own bags or enter the number of plastic bags used.
- Enter or scan a membership card.
- Pay with banknotes, coins, credit, debit or a gift card; the station gives change and prints a receipt.

Attendants log in with a password to refill or empty the coin and banknote units, change printer paper and ink, and start up or shut down the station.

The `Diagrams/` folder holds the design documents: state diagrams, sequence diagrams and class diagrams for scanning and bagging, payment and membership, and maintenance.

## Tech stack

- Java with Swing
- MigLayout and JGoodies Forms (jars in `SelfCheckoutSystem - Software/`)
- JUnit 4 for tests
- Eclipse project files for each module

## Project structure

```
SelfCheckoutSystem - Hardware - v3.0/   hardware simulation library (org.lsmr.selfcheckout)
SelfCheckoutSystem - Software/          controller logic (Software) and GUI (stationGUI)
SelfCheckoutSystem - Tests/             JUnit tests for the software classes
Diagrams/                               design diagrams (PDF and PNG)
```

## Running it

Requires a JDK. From the repository root, compile the hardware library and the software together:

```
W="SelfCheckoutSystem - Software"
CP="$W/miglayout15-swing.jar:$W/jgoodies-common-1.8.0.jar:$W/jgoodies-forms-1.8.0.jar"
mkdir -p out
find "SelfCheckoutSystem - Hardware - v3.0/src" "$W/src" -name '*.java' | sed 's/.*/"&"/' > sources.txt
javac -d out -cp "$CP" @sources.txt
cp -R "$W/src/Icons" out/
java -cp "out:$CP" Software.SoftwareController
```

On Windows use `;` instead of `:` in the classpath. The Eclipse projects can also be imported directly; run `Software.SoftwareController` from the Software project.

To run the tests, compile `SelfCheckoutSystem - Tests/src` against `out` and a JUnit 4 jar and run them with `org.junit.runner.JUnitCore`.
