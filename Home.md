Welcome to the alexandria-v2 wiki!

Reindex with error catch

```ruby
Image.all.each_with_index do |image, idx|
  begin
    puts idx
    image.update_index
  rescue Oargun::RDF::Controlled::ControlledVocabularyError
    puts 'err'
  rescue ActiveFedora::ConstraintError
    puts "constraint error #{image.id}"
  end
end
```