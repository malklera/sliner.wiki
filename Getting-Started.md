```go
package main

import (
	"github.com/malklera/sliner/pkg/liner"
	"log"
)

func main() {
	line := liner.NewLiner()
	defer line.Close()

	log.Println("What is the best language?")

	input, err := line.PrefilledInput("Go", -1)

	if err != nil {
		log.Fatalf("Error with the input: %v", err)
	}

	log.Printf("The best language is '%s'", input)
}
```
