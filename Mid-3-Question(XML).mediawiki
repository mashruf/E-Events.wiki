<pre><?xml version="1.0" encoding="UTF-8"?>
<prime_number_and_maximum_value>
  <prime_number_checking parameter="number">
    <if >
      number>1:
      <for>
        i in range(2,number):
        <if>
          (number%i)==0:
          <print>number, "is a prime number:"</print>
          <return>False</return>
          <break></break>
        </if>
        <else>
          <print>number, "is a prime number:"</print>
          <return>True</return>
        </else>
      </for>
    </if>
    <else>
      <print>number, "is a prime number:"</print>
      <return>False</return>
    </else>
  </prime_number_checking>
  <maximum_value parameter="array,arr_length">
    maximum=array[0]
    <for>
      i in range(1,arr_length)
      <if>
        array[i]>maximum:
        maximum=array[i]
        </if>
    </for>
    <return>
      maximum
    </return>
  </maximum_value>
</prime_number_and_maximum_value>
</pre>